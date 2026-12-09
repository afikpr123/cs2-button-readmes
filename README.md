# CS2 button input for CounterStrikeSharp plugins

Choose the button you want, then paste the example into the plugin that owns its behavior. The snippets target CounterStrikeSharp API **1.0.376** and **.NET 10**. A Linux server needs a CounterStrikeSharp host release compatible with its CS2 build. These are source snippets for existing plugins.

| Default button | Guide | What the server can do |
| --- | --- | --- |
| F3 | [Autobuy](F3/README.md) | Catch a press and optionally block autobuy before it runs. |
| F4 | [Rebuy](F4/README.md) | Catch a press and optionally block rebuy before it runs. |
| G | [Drop](G/README.md) | Block the server-side drop at the initial press on the verified Linux x64 build. Stock G exposes a press only. |
| E | [Use and Hold E](E/README.md) | Run an action after a 500 ms hold, or observe press, repeat, and release. Stock use continues. |
| F | [Inspect and Hold F](F/README.md) | Run an action after a 550 ms hold, or observe press, repeat, and release. Stock inspect continues. |
| Space | [Jump](Space/README.md) | Observe the jump action. |
| Ctrl | [Crouch](Ctrl/README.md) | Observe the crouch action. |
| R | [Reload](R/README.md) | Observe the reload action. |
| Mouse 1 | [Primary attack](Mouse1/README.md) | Observe the primary attack action. |
| Mouse 2 | [Secondary attack](Mouse2/README.md) | Observe the secondary attack action. |
| Tab | [Scoreboard](Tab/README.md) | Observe the scoreboard action when its state reaches the server. |

**1–9, X, F1, F2 and F5 keep their stock behavior.** A weapon-slot action can send the selected weapon to the server. An empty slot can send nothing. F1/F2 are handled in the stock vote interface, and F5 takes a local screenshot. The menu should use its existing click handling for numbered rows.

The game sends actions according to the player's bindings and input focus. A menu that captures the cursor may change which actions the client sends. Test the open and close paths separately, especially while the cursor is visible. Each plugin should close its actual HUD and release any cursor capture when its menu closes, a player dies or disconnects, the round or map changes, configuration reloads, or the plugin unloads. Give each consuming action one owner across the server. For G, the supplied hook also prevents a second pasted copy from acquiring the same native route.

## Add the press helper for F3, F4 or G

Paste this block once into a source file in the plugin that uses any of those three buttons. Plugins can each include a local copy. In the plugin class add `private readonly InputPulses _inputPulses = new();`, call `_inputPulses.Attach(this);` in the existing `Load` before registering the button, and call `_inputPulses.Stop();` in the existing `Unload`. Use the selected button's guide for its registration and removal.

Replace the sample callback with your existing menu method. The enabled predicate runs both in the input listener and before the deferred callback. Keep it to inexpensive state and permission checks. Put HUD changes and gameplay calls in the callback. On the game thread, call `_inputPulses.Forget(player.Slot)` when the relevant menu closes, or `_inputPulses.Reset()` on a plugin-specific configuration change. The helper resets on stock lifecycle events. Its default debounce is 150 ms per player and action.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using CounterStrikeSharp.API;
using CounterStrikeSharp.API.Core;
using Microsoft.Extensions.Logging;

internal sealed class InputPulses
{
    private static readonly TimeSpan MinimumPulseInterval = TimeSpan.FromMilliseconds(150);
    private readonly Dictionary<(int Slot, string Action), Pulse> _pending = new();
    private readonly Dictionary<(int Slot, string Action), (PlayerIdentity Player, long Timestamp)> _last = new();
    private readonly Dictionary<int, long> _slotVersions = new();
    private BasePlugin? _owner;
    private bool _active;
    private bool _mapEnding;
    private long _generation;
    private Exception? _error;
    private long? _lastLog;

    public void Attach(BasePlugin owner)
    {
        if (_owner is not null)
            throw new InvalidOperationException("Attach InputPulses once per plugin instance.");

        _owner = owner;
        _active = true;
        owner.RegisterListener<Listeners.OnTick>(Deliver);
        owner.RegisterListener<Listeners.OnClientPutInServer>(Forget);
        owner.RegisterListener<Listeners.OnClientDisconnect>(Forget);
        owner.RegisterListener<Listeners.OnMapStart>(_ =>
        {
            Reset();
            _mapEnding = false;
        });
        owner.RegisterListener<Listeners.OnMapEnd>(() =>
        {
            _mapEnding = true;
            Reset();
        });
        owner.RegisterEventHandler<EventRoundStart>((_, _) => { Reset(); return HookResult.Continue; });
        owner.RegisterEventHandler<EventRoundEnd>((_, _) => { Reset(); return HookResult.Continue; });
        owner.RegisterEventHandler<EventPlayerDeath>((death, _) =>
        {
            if (death.Userid is { IsValid: true } player)
                Forget(player.Slot);
            return HookResult.Continue;
        });
    }

    public bool TryQueue(CCSPlayerController? player, string action,
        Func<CCSPlayerController, bool> enabled, Action<CCSPlayerController> onPressed)
    {
        if (!_active || _mapEnding) return false;
        try
        {
            if (ReadIdentity(player) is not { } identity || !enabled(player!))
                return false;

            var key = (identity.Slot, action);
            var now = Stopwatch.GetTimestamp();
            if (_last.TryGetValue(key, out var last) && last.Player == identity &&
                Stopwatch.GetElapsedTime(last.Timestamp, now) < MinimumPulseInterval)
                return true; // An owned duplicate still needs the same suppression decision.

            _last[key] = (identity, now);
            _pending[key] = new Pulse(identity, _generation, _slotVersions.GetValueOrDefault(identity.Slot),
                enabled, onPressed);
            return true;
        }
        catch (Exception error)
        {
            _error ??= error;
            return false;
        }
    }

    public void Forget(int slot)
    {
        _slotVersions[slot] = _slotVersions.GetValueOrDefault(slot) + 1;
        foreach (var key in _pending.Keys.Where(key => key.Slot == slot).ToArray())
            _pending.Remove(key);
        foreach (var key in _last.Keys.Where(key => key.Slot == slot).ToArray())
            _last.Remove(key);
    }

    public void Reset()
    {
        _generation++;
        _slotVersions.Clear();
        _pending.Clear();
        _last.Clear();
    }

    public void Stop()
    {
        _active = false;
        Reset();
        _error = null;
        // CounterStrikeSharp disposes the listeners registered by the owning BasePlugin.
    }

    private void Deliver()
    {
        if (!_active || _mapEnding) return;
        if (_error is { } error)
        {
            _error = null;
            var now = Stopwatch.GetTimestamp();
            if (_lastLog is not { } lastLog || Stopwatch.GetElapsedTime(lastLog, now).TotalSeconds >= 5)
            {
                _lastLog = now;
                _owner!.Logger.LogWarning(error, "A player input predicate or callback failed.");
            }
        }

        if (_pending.Count == 0) return;
        var batch = _pending.Values.ToArray();
        _pending.Clear();
        foreach (var input in batch)
        {
            if (!IsCurrent(input)) continue;
            try
            {
                var player = Utilities.GetPlayerFromSlot(input.Player.Slot);
                if (ReadIdentity(player) == input.Player && input.Enabled(player!) && IsCurrent(input))
                    input.Callback(player!);
            }
            catch (Exception callbackError)
            {
                _error ??= callbackError;
            }
        }
    }

    private bool IsCurrent(Pulse input) => _active && !_mapEnding &&
        input.Generation == _generation &&
        input.SlotVersion == _slotVersions.GetValueOrDefault(input.Player.Slot);

    private static PlayerIdentity? ReadIdentity(CCSPlayerController? player)
    {
        if (player is not { IsValid: true, IsBot: false, IsHLTV: false, PawnIsAlive: true,
                Connected: PlayerConnectedState.Connected } ||
            player.PlayerPawn.Value is not { IsValid: true })
            return null;

        return new PlayerIdentity(player.Slot, player.SteamID, player.EntityHandle.Raw,
            player.Handle, player.PlayerPawn.Raw);
    }

    private readonly record struct PlayerIdentity(int Slot, ulong SteamId, uint ControllerHandle,
        nint ControllerPointer, uint PawnHandle);
    private readonly record struct Pulse(PlayerIdentity Player, long Generation, long SlotVersion,
        Func<CCSPlayerController, bool> Enabled, Action<CCSPlayerController> Callback);
}
```

For E, F and the other sampled actions, use the separate [sampled input helper](SAMPLED-BUTTONS.md). A plugin can use both helpers when it needs both kinds of input.

## Test your plugin

- For F3/F4, test with and without a consuming handler, outside a buy zone, after buy time, and with buying disabled by the game mode.
- For G, verify the build first, then test stock drop with no consuming handler. Test consumption with a droppable weapon, with a knife, and with no equipped weapon. Check whether the client briefly predicts a drop before the server corrects it.
- For sampled actions, compare a tap with a long hold. Test release and repeat, then die or disconnect during a hold. Some client UIs stop forwarding gameplay input, and taps between server samples can be missed.

The December F3, F4 and G routes were traced statically. The snippets compiled against CounterStrikeSharp APIs 1.0.376 and 1.0.380. Menu display, cursor release and physical-key delivery still need a live server test. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376](https://github.com/roflmuffin/CounterStrikeSharp/releases/tag/v1.0.376)
