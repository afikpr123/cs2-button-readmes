# Run a CS2 action after a hold

Open a menu or run another feature after the player keeps a button down for a configurable duration. The examples observe the game's input state while the normal action continues.

**[All buttons](README.md#button-reference)** · **[Press guide](README-PRESS.md)**

## Quick start

1. **Choose a supported button.** Each supported guide below includes its own copy-paste example.
2. **Copy and connect the helper once.** Follow its setup for your plugin's `Load` and `Unload`. [Sampled button helper](SAMPLED-BUTTONS.md)
3. **Paste the button registration.** Set the hold duration and replace the sample chat message with your menu or feature callback.

## Button reference

| Hold guide | Default action | Starting threshold |
| --- | --- | --- |
| [Hold E](E/README-HOLD.md) | Use | 500 ms |
| [Hold F](F/README-HOLD.md) | Inspect | 550 ms |
| [Hold Space](Space/README-HOLD.md) | Jump | 350 ms |
| [Hold Ctrl](Ctrl/README-HOLD.md) | Crouch | 350 ms |
| [Hold R](R/README-HOLD.md) | Reload | 350 ms |
| [Hold Mouse 1](Mouse1/README-HOLD.md) | Primary attack | 350 ms |
| [Hold Mouse 2](Mouse2/README-HOLD.md) | Secondary attack | 350 ms |
| [Hold Tab](Tab/README-HOLD.md) | Scoreboard | 350 ms |
| [G hold limits and drop blocking](G/README-HOLD.md) | Drop | Press only |
| [F3 hold limits](F3/README-HOLD.md) | Autobuy | Press only |
| [F4 hold limits](F4/README-HOLD.md) | Rebuy | Press only |
| [Comma hold limits](Comma/README-HOLD.md) | `buyammo1` | Press only |
| [Period hold limits](Period/README-HOLD.md) | `buyammo2` | Press only |

G, F3, F4, comma, and period send a command with no duration or release. Their Hold pages explain the limit and link to the Press examples.

## Copy-paste example

This example runs once after the server observes E down for 500 ms. Paste it into your existing `Load` after creating `_sampled` and before registering the tick listener. [Sampled button setup](SAMPLED-BUTTONS.md#wire-it-into-the-existing-plugin)

```csharp
_sampled.Add(PlayerButtons.Use,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold E received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(500),
    });
```

To use both modes on one button, add it once and handle both `Pressed` and `Held` in its callback. A press also fires at the start of a hold. [Press guide](README-PRESS.md)

## Test it

Try a short tap, a hold past the threshold, and another hold after release. Expect one callback per long hold. Compare with the HUD cursor visible because client focus can affect delivery.

The examples target CounterStrikeSharp API 1.0.376 and .NET 10. Live Linux key delivery remains untested.
