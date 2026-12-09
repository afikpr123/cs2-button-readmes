# Press F4 · Rebuy

Open your menu or run another plugin action when a player presses default F4. The example observes `rebuy` and can also block the server purchase.

**[All buttons](../README.md#button-reference)** · **[Hold F4](README-HOLD.md)**

## Quick start

1. **Copy the helper.** Add [InputPulses.cs](../README.md#add-the-press-helper-for-f3-f4-or-g) to your plugin once.
2. **Register F4.** Add the field and handler below. Register the listener in your existing `Load` and stop the helper in `Unload`.
3. **Connect your menu.** Replace the chat callback with your menu method. Set `ConsumeRebuy` to `true` to stop stock rebuy when your plugin accepts the action.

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
AddCommandListener("rebuy", OnRebuy, HookMode.Pre);
```

Add these members inside your plugin class.

```csharp
private const bool ConsumeRebuy = false;

private HookResult OnRebuy(CCSPlayerController? player, CommandInfo command)
{
    bool enrolled = _inputPulses.TryQueue(
        player,
        "rebuy",
        static _ => true,
        static current => current.PrintToChat("[Input] Rebuy pressed."));

    return enrolled && ConsumeRebuy ? HookResult.Handled : HookResult.Continue;
}
```

Call `_inputPulses.Stop();` once in your existing `Unload`. The menu callback runs on a server tick. Replace `static _ => true` with a side-effect-free enabled or permission check to limit who can trigger it.

## Test it

- Save a loadout and press default F4 as a living player inside and outside the buy zone, then after buy time. Expect one callback per press. With `ConsumeRebuy = false`, stock rebuy follows normal buying rules.
- Set `ConsumeRebuy` to `true` and press F4 again when rebuy would ordinarily succeed. Expect the callback without a rebuy purchase.

Static tracing of the Dec 8, 2026 Windows client found that it forwards `rebuy` before checking buy eligibility. It needs a local pawn and a client state that permits sending. The hook follows the player's `rebuy` action, including if they have rebound it. Live Linux delivery remains untested. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp client-command hook](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)
