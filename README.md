# CS2 Button Input Guides

Detect stock key presses and supported holds in **Counter-Strike 2 (CS2)** with C# examples for existing **CounterStrikeSharp** plugins. Use them to open a `custom_hud_layout` menu, trigger a feature, or intercept actions such as autobuy and weapon drop. Players can keep their existing keybinds.

**[Press guide](README-PRESS.md)** · **[Hold guide](README-HOLD.md)** · [Button reference](#button-reference)

## Quick start

1. **Choose a button and when it should fire.** A press fires on the initial input. A hold waits for a threshold. For instance, the [Hold E example](E/README-HOLD.md) fires once after 500 ms.
2. **Copy the helper into your plugin once.** Use the [press helper](#add-the-press-helper-for-f3-f4-or-g) for F3, F4, G, comma, and period. Use the [sampled button helper](SAMPLED-BUTTONS.md) for the other buttons.
3. **Connect your feature.** Follow the button guide to wire it into your existing `Load` and `Unload`. Replace the sample chat message with your menu method or other action, then test it on your server.

The snippets live inside the plugin that uses them. They need .NET 10 and a CounterStrikeSharp host that supports your CS2 server build.

## Use with an AI coding assistant

Give your assistant the [plain-text guide index](https://raw.githubusercontent.com/afikpr123/cs2-button-readmes/main/llms.txt) and tell it which key you want, whether it should fire on press or hold, and which CS2 server build you use. Tools that open the repository can also read the [coding agent guide](AGENTS.md).

> Use these guides to add a 500 ms hold on the stock E action to my CounterStrikeSharp plugin. Call my existing menu opener and keep normal Use behavior.

## Button reference

| Default button | CS2 action | Press | Hold |
| --- | --- | --- | --- |
| F3 | Autobuy | [Press F3](F3/README.md) | [F3 limits](F3/README-HOLD.md) |
| F4 | Rebuy | [Press F4](F4/README.md) | [F4 limits](F4/README-HOLD.md) |
| G | Drop weapon | [Press G](G/README.md) | [G limits](G/README-HOLD.md) |
| Comma (`,` / `<`) | `buyammo1` | [Press comma](Comma/README.md) | [Comma limits](Comma/README-HOLD.md) |
| Period (`.` / `>`) | `buyammo2` | [Press period](Period/README.md) | [Period limits](Period/README-HOLD.md) |
| E | Use | [Press E](E/README.md) | [Hold E](E/README-HOLD.md) |
| F | Inspect | [Press F](F/README.md) | [Hold F](F/README-HOLD.md) |
| Space | Jump | [Press Space](Space/README.md) | [Hold Space](Space/README-HOLD.md) |
| Ctrl | Crouch | [Press Ctrl](Ctrl/README.md) | [Hold Ctrl](Ctrl/README-HOLD.md) |
| R | Reload | [Press R](R/README.md) | [Hold R](R/README-HOLD.md) |
| Mouse 1 | Primary attack | [Press Mouse 1](Mouse1/README.md) | [Hold Mouse 1](Mouse1/README-HOLD.md) |
| Mouse 2 | Secondary attack | [Press Mouse 2](Mouse2/README.md) | [Hold Mouse 2](Mouse2/README-HOLD.md) |
| Tab | Scoreboard | [Press Tab](Tab/README.md) | [Hold Tab](Tab/README-HOLD.md) |

**Stock behavior.** F3, F4, G, comma, and period are press-only inputs. Your plugin can block autobuy, rebuy, and the server-side weapon drop when it takes ownership of those actions. G requires the [verified Linux x64 build](G/README.md). The sampled buttons leave normal gameplay active. The guides follow the player's existing bindings and leave 1–9, X, F1, F2, and F5 alone.

## Test your plugin

- Try a tap, a hold, and a second input after release. For F3, F4, and G, also test with the plugin's capture disabled to check the stock action.
- Test with your menu open and closed. A HUD cursor can change which actions CS2 sends. Release the cursor and clear pending input when the menu closes or the player session ends.

The snippets compiled against CounterStrikeSharp API 1.0.376 and 1.0.380. A live test confirmed that comma and period reached the server. The December F3, F4, and G routes were traced statically and still need a live Linux test. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376](https://github.com/roflmuffin/CounterStrikeSharp/releases/tag/v1.0.376)

## Add the press helper for F3, F4 or G

Use this same helper for comma and period. Paste it into a file named `InputPulses.cs`. In your plugin class, add `private readonly InputPulses _inputPulses = new();`. Call `_inputPulses.Attach(this)` before registering the button in `Load`, and call `_inputPulses.Stop()` in `Unload`. The button guide supplies the remaining registration and cleanup code.

Keep the enabled check limited to state and permissions. Put menu changes in the callback, which runs on a server tick. On the game thread, call `_inputPulses.Forget(player.Slot)` when the menu closes and `_inputPulses.Reset()` when your configuration changes. The default debounce is 150 ms per player and action.

<details>
<summary>Show the copy-paste InputPulses helper</summary>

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

</details>
