# Press F3 · Autobuy

Open your menu or run another plugin action when a player presses default F3. The example intercepts `autobuy` before the server buys anything.

**[All buttons](../README.md#button-reference)** · **[Hold F3](README-HOLD.md)**

## Quick start

1. **Copy the helper.** Add [InputPulses.cs](../README.md#add-the-press-helper-for-f3-f4-or-g) to your plugin once.
2. **Register F3.** Add the field and handler below. Register the listener in your existing `Load` and stop the helper in `Unload`.
3. **Connect your menu.** Replace the chat callback with your menu method. Set `ConsumeAutoBuy` to `false` if stock autobuy should still run.

## Copy-paste example

Add these imports at the top of your plugin file.

```csharp
using CounterStrikeSharp.API.Core;
using CounterStrikeSharp.API.Modules.Commands;
```

Add the helper field once to your plugin class. Omit the field if another action already uses it.

```csharp
private readonly InputPulses _inputPulses = new();
```

Add this to your existing `Load`. Call `Attach` once per plugin instance, even if several button guides use the same helper.

```csharp
_inputPulses.Attach(this);
AddCommandListener("autobuy", OnAutoBuy, HookMode.Pre);
```

Add these members inside your plugin class.

```csharp
private const bool ConsumeAutoBuy = true;

private HookResult OnAutoBuy(CCSPlayerController? player, CommandInfo command)
{
    bool enrolled = _inputPulses.TryQueue(
        player,
        "autobuy",
        static _ => true,
        static current => current.PrintToChat("[Input] Autobuy pressed."));

    return enrolled && ConsumeAutoBuy ? HookResult.Handled : HookResult.Continue;
}
```

Call `_inputPulses.Stop();` once in your existing `Unload`. The menu callback runs on a server tick. Replace `static _ => true` with a side-effect-free enabled or permission check to limit who can trigger it.

## Test it

- Press default F3 as a living player inside and outside the buy zone, then after buy time. Expect one callback per press and no autobuy purchase with `ConsumeAutoBuy = true`.
- Set `ConsumeAutoBuy` to `false` and test inside the buy zone when a purchase can succeed. Check that manual buying still follows normal rules in both settings.

Static tracing of the Dec 8, 2026 Windows client found that it forwards `autobuy` before checking buy eligibility. It needs a local pawn and a client state that permits sending. The hook follows the player's `autobuy` action, including if they have rebound it. Live Linux delivery remains untested. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp client-command hook](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)
