# Press a button to open a CS2 menu

Use this guide for an action on the initial press. The server receives gameplay actions based on the player's current binds and input focus. These snippets target CounterStrikeSharp API 1.0.376 and .NET 10.

| Press guide | Default action | Stock behavior |
| --- | --- | --- |
| [E](E/README.md) | `+use` | Normal use can still run. |
| [F](F/README.md) | `+lookatweapon` | Normal weapon inspection can still run. |
| [G](G/README.md) | `drop` | The verified Linux pre-hook blocks the server-side drop when your plugin accepts the action. |
| [F3](F3/README.md) | `autobuy` | The command listener can observe or block stock autobuy. |
| [F4](F4/README.md) | `rebuy` | The command listener can observe or block stock rebuy. |
| [Space](Space/README.md) | `+jump` | Normal jumping can still run. |
| [Ctrl](Ctrl/README.md) | `+duck` | Normal crouching can still run. |
| [R](R/README.md) | `+reload` | Normal reloading can still run. |
| [Mouse 1](Mouse1/README.md) | `+attack` | Normal primary attack can still run. |
| [Mouse 2](Mouse2/README.md) | `+attack2` | Normal secondary attack can still run. |
| [Tab](Tab/README.md) | `+showscores` | The stock scoreboard can still open. |

## Press E or F

Copy the [sampled button helper](SAMPLED-BUTTONS.md) and follow its plugin wiring. Paste the selected registration into your existing `Load` after creating `_sampled` and before registering the tick listener. Replace the chat line with your menu callback. Use either registration or both.

```csharp
_sampled.Add(PlayerButtons.Use, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press E received.");
});

_sampled.Add(PlayerButtons.Inspect, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press F received.");
});
```

The callback fires on the first server sample that sees the action go down. A longer hold uses the same initial press and adds no further callbacks in this example. Release the action before pressing again. Very short taps can fall between samples. Use [the hold guide](README-HOLD.md) to fire after the player keeps the button down. If you need both behaviors on one key, handle `Pressed` and `Held` in the same registration.

## Press G and block the stock drop

Copy the [common press queue](README.md#add-the-press-helper-for-f3-f4-or-g) and the [G/drop integration](G/README.md). Use `OnGPressed` for your menu and `CaptureG` to decide which players your plugin owns. The native pre-hook blocks the authoritative drop immediately when the queue accepts it, and the menu callback runs on a server tick. A tap and the start of a hold both send `drop`. The client can briefly show its predicted drop.

The G hook was verified statically against Linux x64 CS2 1.42.0.1, Steam build `27215354`. Its binary guard skips installation on other builds. The guide includes the live check for pressing G outside a buy zone and confirming that the weapon stays in the player's inventory. Live Linux input delivery has yet to be tested.

## Test with your HUD

Compare each action with the HUD cursor off and on. When your HUD owns the action, base the enabled check and cleanup on its real open and focused state.
