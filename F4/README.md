# Press F4 · Rebuy

The default F4 binding is `rebuy`. Stock CS2 uses it to attempt to repurchase saved equipment. CounterStrikeSharp can observe the command and stop the server's purchase before it runs. Each command invocation is a press event with no held or released state. Any key bound to `rebuy` can trigger the callback. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg)

See the [Hold F4 guide](README-HOLD.md) for the limits of the stock action.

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
AddCommandListener("rebuy", OnRebuy, HookMode.Pre);
```

Add this method to the class. Replace the final argument to `TryQueue` with your menu method, such as `ToggleMenu`. The sample observes F4 while leaving stock rebuy enabled. Set `ConsumeRebuy` to `true` to suppress rebuy when the helper accepts the input.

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

Call `_inputPulses.Stop();` once in your existing `Unload`. The helper delivers callbacks on a server tick and cancels stale input at lifecycle boundaries. Replace `static _ => true` with a side-effect-free enabled or permission check if only some players should trigger the action.

## Verify on Linux

Static tracing of the Dec 8, 2026 Windows client found that it forwards `rebuy` before checking buy-zone, buy-time, money, or inventory eligibility. It still requires a local pawn and a client state that permits sending. On a Linux test server, save a loadout and press default F4 as a living player inside and outside the buy zone, then after buy time. Check that the callback occurs in each case and stock rebuy follows normal buying rules. Repeat with consumption enabled and verify no rebuy purchase occurs even when it would ordinarily succeed. Live Linux delivery has not been verified here. [CounterStrikeSharp command listener](https://docs.cssharp.dev/api/CounterStrikeSharp.API.Core.BasePlugin.html) · [CounterStrikeSharp client-command hook](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)
