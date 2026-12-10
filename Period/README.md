# Press Period · `buyammo2`

Open a menu or run another plugin action from the physical period key (`.`). With stock binds, it sends the legacy `buyammo2` command. On layouts where Shift+Period types `>`, both gestures use the same bound key and can reach this listener as the same action. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg)

**[All buttons](../README.md#button-reference)** · **[Hold Period](README-HOLD.md)**

## Quick start

1. **Copy the helper.** Add [InputPulses.cs](../README.md#add-the-press-helper-for-f3-f4-or-g) to your plugin once.
2. **Register Period.** Add the field and handler below. Register the pre-listener in your existing `Load` and stop the helper in `Unload`.
3. **Connect your menu.** Replace the chat callback with your menu method. The listener consumes the legacy command when your plugin accepts it.

## Copy-paste example

Add these imports at the top of your plugin file.

```csharp
using CounterStrikeSharp.API.Core;
using CounterStrikeSharp.API.Modules.Commands;
```

Add the helper field once inside your plugin class.

```csharp
private readonly InputPulses _inputPulses = new();
```

Add this to your existing `Load`. Call `Attach` once per plugin instance if you use multiple button guides.

```csharp
_inputPulses.Attach(this);
AddCommandListener("buyammo2", OnBuyAmmo2, HookMode.Pre);
```

Add this handler inside your plugin class.

```csharp
private HookResult OnBuyAmmo2(CCSPlayerController? player, CommandInfo command)
{
    bool accepted = _inputPulses.TryQueue(
        player,
        "buyammo2",
        static _ => true,
        static current => current.PrintToChat("[Input] Period pressed."));

    return accepted ? HookResult.Handled : HookResult.Continue;
}
```

Call `_inputPulses.Stop();` once in your existing `Unload`. Your callback runs on a server tick. Use a side-effect-free enabled or permission predicate in place of `static _ => true` to limit who can trigger it.

## Test it

- Press the stock key with the plugin disabled. A live server reported `Unknown command: buyammo2` on this press, confirming command arrival in that test.
- Enable the listener and press again as a living player. Expect the sample callback and no unknown-command reply when the listener handles it. Try with your HUD cursor on and off.

The live check established command receipt. The CounterStrikeSharp integration and reply suppression still need a live check. This route provides a press only. [CounterStrikeSharp client-command hook](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)
