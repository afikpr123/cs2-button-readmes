# Press F3 · Autobuy

The default F3 binding is `autobuy`. Stock CS2 uses it to attempt automatic purchases from the player's autobuy list. CounterStrikeSharp can observe the command and stop the server's purchase before it runs. Each command invocation is a press event with no held or released state. Any key bound to `autobuy` can trigger the callback. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg)

See the [Hold F3 guide](README-HOLD.md) for the limits of the stock action.

## Add it to your plugin

Copy the [common input helper](../README.md) into your existing CounterStrikeSharp project. Use these imports if your file needs them.

```csharp
using CounterStrikeSharp.API.Core;
using CounterStrikeSharp.API.Modules.Commands;
```

Add the helper field once to your plugin class. Omit the field if another action already uses it.

```csharp
private readonly InputPulses _inputPulses = new();
```

Inside your existing `Load`, call `Attach` once for the helper, then register the listener.

```csharp
_inputPulses.Attach(this);
AddCommandListener("autobuy", OnAutoBuy, HookMode.Pre);
```

Add this method to the class. Replace the final argument to `TryQueue` with your menu method, such as `ToggleMenu`. Set `ConsumeAutoBuy` to `false` to receive callbacks while leaving stock autobuy enabled.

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

Call `_inputPulses.Stop();` once in your existing `Unload`. The helper delivers callbacks on a server tick and cancels stale input at lifecycle boundaries. Replace `static _ => true` with a side-effect-free enabled or permission check if only some players should trigger the action.

## Verify on Linux

Static tracing of the Dec 8, 2026 Windows client found that it forwards `autobuy` before checking buy-zone, buy-time, money, or inventory eligibility. It still requires a local pawn and a client state that permits sending. On a Linux test server, press default F3 as a living player inside and outside the buy zone, then after buy time. With consumption enabled, expect the callback without a purchase or inventory change. Also confirm manual buying still follows the server's existing rules. Live Linux delivery has not been verified here. [CounterStrikeSharp command listener](https://docs.cssharp.dev/api/CounterStrikeSharp.API.Core.BasePlugin.html) · [CounterStrikeSharp client-command hook](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)
