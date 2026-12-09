# Sampled button helper for CounterStrikeSharp 1.0.376

Paste this helper once into your existing plugin. Register whichever actions you need on the same instance. Each game tick reads the current action levels from the living player's movement services. The helper reports sampled presses and releases, fires Held once after the configured threshold, and optionally repeats while the action remains down. The player's normal gameplay action still runs.

The sample sees actions sent by CS2. Rebinds, stock overlays and `custom_hud_layout` cursor capture can change what the client sends. A tap that begins and ends between samples can be missed. A client action suppressed entirely by the game has no observable edge. [CounterStrikeSharp 1.0.376 button model](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/Core/Model/CCSPlayerController.cs) · [Engine button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/Generated/Schema/Enums/InputBitMask_t.g.cs)

## Copy into `SampledButtons.cs`

This is a complete C# source file for a .NET 10 CounterStrikeSharp 1.0.376 plugin project.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using CounterStrikeSharp.API;
using CounterStrikeSharp.API.Core;

internal sealed class SampledButtons(Action<Exception>? reportError = null) : IDisposable
{
    public enum Phase { Pressed, Held, Repeated, Released }

    public sealed record Timing
    {
        public TimeSpan HoldThreshold { get; init; } = TimeSpan.FromMilliseconds(350);
        public TimeSpan? RepeatInterval { get; init; }
        public TimeSpan Debounce { get; init; } = TimeSpan.FromMilliseconds(120);
    }

    public readonly record struct Input(CCSPlayerController Player, PlayerButtons Button, Phase Phase, TimeSpan Duration);

    private sealed record Binding(Action<Input> Callback, Timing Timing, Func<CCSPlayerController, bool>? Enabled);
    private readonly record struct Identity(int Slot, ulong SteamId, uint Controller, nint ControllerPointer, uint Pawn, nint PawnPointer);
    private readonly record struct Pending(Session Session, PlayerButtons Button, Binding Binding, Phase Phase, TimeSpan Duration);

    private sealed class Session(Identity identity)
    {
        public Identity Identity { get; } = identity;
        public Dictionary<PlayerButtons, Stroke> Strokes { get; } = new();
    }

    private sealed class Stroke(bool down)
    {
        public bool Down = down;
        public bool Armed;
        public bool Held;
        public long? Started;
        public long LastRepeat;
    }

    private readonly Dictionary<PlayerButtons, Binding> bindings = new();
    private readonly Dictionary<int, Session> sessions = new();
    private bool stopped;
    private bool ticking;

    public void Add(PlayerButtons button, Action<Input> callback, Timing? timing = null,
        Func<CCSPlayerController, bool>? enabled = null)
    {
        ObjectDisposedException.ThrowIf(stopped, this);
        ArgumentNullException.ThrowIfNull(callback);
        var bit = (ulong)button;
        if (bit == 0 || (bit & (bit - 1)) != 0)
            throw new ArgumentException("Register one gameplay action at a time.", nameof(button));
        timing ??= new Timing();
        if (timing.HoldThreshold < TimeSpan.Zero || timing.Debounce < TimeSpan.Zero ||
            timing.RepeatInterval is { } repeat && repeat <= TimeSpan.Zero)
            throw new ArgumentOutOfRangeException(nameof(timing));
        bindings.Add(button, new Binding(callback, timing, enabled));
    }

    public void Forget(int slot) => sessions.Remove(slot);
    public void Reset() => sessions.Clear();

    public void Dispose()
    {
        stopped = true;
        Reset();
        bindings.Clear();
    }

    public void Tick(IEnumerable<CCSPlayerController> players)
    {
        if (stopped || ticking) return;
        ticking = true;
        try
        {
            var registrations = bindings.ToArray();
            var seen = new HashSet<int>();
            var pending = new List<Pending>();
            var now = Stopwatch.GetTimestamp();

            foreach (var player in players)
            {
                try
                {
                    if (!TryResolve(player, out var identity, out var movement)) continue;
                    var levels = (PlayerButtons)movement!.Buttons.ButtonStates[0];
                    seen.Add(identity.Slot);
                    if (!sessions.TryGetValue(identity.Slot, out var session) || session.Identity != identity)
                        sessions[identity.Slot] = session = new Session(identity);

                    foreach (var (button, binding) in registrations)
                    {
                        if (Enabled(binding, player))
                            Sample(session, button, binding, (levels & button) != 0, now, pending);
                        else
                            session.Strokes.Remove(button);
                    }
                }
                catch (Exception error)
                {
                    Report(error);
                }
            }

            foreach (var slot in sessions.Keys.Where(slot => !seen.Contains(slot)).ToArray())
                Forget(slot);

            foreach (var input in pending)
                Deliver(input);
        }
        finally
        {
            ticking = false;
        }
    }

    private static bool TryResolve(CCSPlayerController? player, out Identity identity, out CPlayer_MovementServices? movement)
    {
        identity = default;
        movement = null;
        if (player is not { IsValid: true, IsBot: false, IsHLTV: false, PawnIsAlive: true,
            Connected: PlayerConnectedState.Connected } || player.Handle == nint.Zero)
            return false;

        var controllerHandle = player.EntityHandle.Raw;
        var pawnHandle = player.PlayerPawn.Raw;
        if (controllerHandle is 0 or uint.MaxValue || pawnHandle is 0 or uint.MaxValue) return false;

        var pawn = player.PlayerPawn.Value;
        if (pawn is not { IsValid: true } || pawn.Handle == nint.Zero || pawn.MovementServices is not { } services)
            return false;

        identity = new Identity(player.Slot, player.SteamID, controllerHandle, player.Handle, pawnHandle, pawn.Handle);
        movement = services;
        return true;
    }

    private static void Sample(Session session, PlayerButtons button, Binding binding, bool down, long now, List<Pending> pending)
    {
        if (!session.Strokes.TryGetValue(button, out var stroke))
        {
            session.Strokes.Add(button, new Stroke(down));
            return;
        }

        if (stroke.Down != down)
        {
            stroke.Down = down;
            if (down)
            {
                if (stroke.Started is { } previous && Stopwatch.GetElapsedTime(previous, now) < binding.Timing.Debounce)
                    return;

                stroke.Armed = true;
                stroke.Held = false;
                stroke.Started = now;
                pending.Add(new Pending(session, button, binding, Phase.Pressed, TimeSpan.Zero));
            }
            else if (stroke.Armed && stroke.Started is { } start)
            {
                stroke.Armed = false;
                pending.Add(new Pending(session, button, binding, Phase.Released, Stopwatch.GetElapsedTime(start, now)));
            }
        }

        if (!down || !stroke.Armed || stroke.Started is not { } started) return;
        var duration = Stopwatch.GetElapsedTime(started, now);
        if (!stroke.Held && duration >= binding.Timing.HoldThreshold)
        {
            stroke.Held = true;
            stroke.LastRepeat = now;
            pending.Add(new Pending(session, button, binding, Phase.Held, duration));
        }
        else if (stroke.Held && binding.Timing.RepeatInterval is { } repeat && Stopwatch.GetElapsedTime(stroke.LastRepeat, now) >= repeat)
        {
            stroke.LastRepeat = now;
            pending.Add(new Pending(session, button, binding, Phase.Repeated, duration));
        }
    }

    private void Deliver(Pending input)
    {
        try
        {
            var slot = input.Session.Identity.Slot;
            if (sessions.GetValueOrDefault(slot) != input.Session) return;
            var player = Utilities.GetPlayerFromSlot(slot);
            if (!TryResolve(player, out var current, out _) || current != input.Session.Identity ||
                !Enabled(input.Binding, player!) || sessions.GetValueOrDefault(slot) != input.Session)
                return;

            input.Binding.Callback(new Input(player!, input.Button, input.Phase, input.Duration));
        }
        catch (Exception error)
        {
            Report(error);
        }
    }

    private bool Enabled(Binding binding, CCSPlayerController player)
    {
        try { return binding.Enabled?.Invoke(player) ?? true; }
        catch (Exception error) { Report(error); return false; }
    }

    private void Report(Exception error)
    {
        try { reportError?.Invoke(error); }
        catch (Exception) { /* A logger failure cannot interrupt input cleanup. */ }
    }
}
```

## Wire it into the existing plugin

Paste these members inside your existing `BasePlugin` subclass. If it already implements `Load` or `Unload`, merge the bodies. Add `using System;`, `using CounterStrikeSharp.API;`, `using CounterStrikeSharp.API.Core;` and `using Microsoft.Extensions.Logging;` at the top of that plugin file. Put each selected button's `Add` call where shown. Register the listeners once, even if you use several buttons.

```csharp
private SampledButtons _sampled = null!;

public override void Load(bool hotReload)
{
    _sampled = new SampledButtons(error => Logger.LogWarning(error, "Sampled input callback failed."));
    // Paste one or more button-specific _sampled.Add(...) calls here.

    RegisterListener<Listeners.OnTick>(() => _sampled.Tick(Utilities.GetPlayers()));
    RegisterListener<Listeners.OnClientDisconnect>(_sampled.Forget);
    RegisterListener<Listeners.OnClientPutInServer>(_sampled.Forget);
    RegisterListener<Listeners.OnMapStart>(_ => _sampled.Reset());
    RegisterListener<Listeners.OnMapEnd>(_sampled.Reset);
    RegisterEventHandler<EventPlayerDeath>((gameEvent, _) =>
    {
        if (gameEvent.Userid is { IsValid: true } player)
            _sampled.Forget(player.Slot);
        return HookResult.Continue;
    });
    RegisterEventHandler<EventRoundEnd>((_, _) => { _sampled.Reset(); return HookResult.Continue; });
    RegisterEventHandler<EventRoundStart>((_, _) => { _sampled.Reset(); return HookResult.Continue; });
}

public override void Unload(bool hotReload) => _sampled?.Dispose();
```

- For HUD actions, pass `enabled: player => IsHudOpenAndFocused(player)` using the real open and focus state in your plugin. The button examples omit this optional predicate and observe all eligible living human players. Keep predicates cheap because the helper checks them during sampling and before a callback.
- When your HUD closes or loses focus, update its open or focus state, then call `_sampled.Forget(player.Slot)`. Release any cursor capture your HUD owns in that same close or focus-loss handler. During a config reload, call `_sampled.Reset()` and close any invalidated HUDs. Use these calls on the game thread.
- The first sample after connection, enabling a binding or forgetting a player establishes the level. An already-down button must return up before a new press can start. Cleanup discards an unfinished stroke without a synthetic release. A debounced press produces no phases. A release comes from an observed up level on an accepted stroke.
- The hold threshold and debounce use monotonic elapsed time. Set `RepeatInterval` to `null` for a single Held event or to a positive time for one repeat at most per game tick, starting after Held. Filter phases in your callback if you only need a specific one.
- Keep the `CCSPlayerController` from `input.Player` inside the synchronous callback. The helper revalidates the session before calling you. Resolve and revalidate the player again if your plugin defers work.

## Verification

The helper, integration block and all eight registrations compiled together against CounterStrikeSharp 1.0.376 and .NET 10. Client delivery and stock effects require a live test. On a Linux test server, check a tap, a hold longer than your threshold, repeated holds and release. Repeat with a stock overlay and your HUD's cursor mode on and off. Close the HUD or reset the round with the action down and verify that a fresh press requires releasing it first. Verify the stock action separately.
