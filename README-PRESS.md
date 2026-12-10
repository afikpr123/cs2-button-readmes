# Run a CS2 action on press

Open a menu or run another feature from the initial press in your existing CounterStrikeSharp plugin. CS2 sends the gameplay action assigned to the player's key.

**[All buttons](README.md#button-reference)** · **[Hold guide](README-HOLD.md)**

## Quick start

1. **Choose a button.** Each guide below includes its own copy-paste example.
2. **Copy its helper once.** Use the press queue for F3, F4, G, comma, and period. Use the sampled button helper for the other buttons. [Press queue](README.md#add-the-press-helper-for-f3-f4-or-g) · [Sampled button helper](SAMPLED-BUTTONS.md)
3. **Connect your action.** Follow the button guide's setup in your existing plugin and replace its sample chat message with your menu or feature callback.

## Button reference

| Press guide | Default action | Stock behavior |
| --- | --- | --- |
| [E](E/README.md) | `+use` | Normal use can still run. |
| [F](F/README.md) | `+lookatweapon` | Normal weapon inspection can still run. |
| [G](G/README.md) | `drop` | The verified Linux pre-hook blocks the server-side drop when your plugin accepts the action. |
| [F3](F3/README.md) | `autobuy` | The command listener can observe or block stock autobuy. |
| [F4](F4/README.md) | `rebuy` | The command listener can observe or block stock rebuy. |
| [Comma (`,` / `<`)](Comma/README.md) | `buyammo1` | Legacy command with live server receipt confirmed. |
| [Period (`.` / `>`)](Period/README.md) | `buyammo2` | Legacy command with live server receipt confirmed. |
| [Space](Space/README.md) | `+jump` | Normal jumping can still run. |
| [Ctrl](Ctrl/README.md) | `+duck` | Normal crouching can still run. |
| [R](R/README.md) | `+reload` | Normal reloading can still run. |
| [Mouse 1](Mouse1/README.md) | `+attack` | Normal primary attack can still run. |
| [Mouse 2](Mouse2/README.md) | `+attack2` | Normal secondary attack can still run. |
| [Tab](Tab/README.md) | `+showscores` | The stock scoreboard can still open. |

## Copy-paste example

To handle E or F, paste either or both registrations into your existing `Load` after creating `_sampled` and before registering the tick listener. [Sampled button setup](SAMPLED-BUTTONS.md#wire-it-into-the-existing-plugin)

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

The example fires at the first sampled press. A longer hold produces the same initial callback. Use one registration and handle both `Pressed` and `Held` if you need both behaviors on one button. [Hold guide](README-HOLD.md)

## Test it

- Tap, release, then press again. Very short taps can fall between server samples. Test with the HUD cursor on and off because client focus can change what reaches the server.
- For G, test outside a buy zone. Confirm that your callback runs and the weapon stays in the player's server inventory. The client may briefly show a predicted drop. [Press G integration and tests](G/README.md)

The examples target CounterStrikeSharp API 1.0.376 and .NET 10. A live test confirmed comma and period reach the server. F3, F4, and G were traced statically and still need a live Linux test. The G hook loads only on the verified Linux x64 CS2 1.42.0.1 binary, Steam build `27215354`.
