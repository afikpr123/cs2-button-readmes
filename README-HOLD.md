# Hold a CS2 button

Use these guides to run an action once after a button stays down. The hold duration is configurable. These examples observe the game's input state while the normal action continues.

| Button | Starting threshold | Guide |
| --- | --- | --- |
| E | 500 ms | [Hold E](E/README-HOLD.md) |
| F | 550 ms | [Hold F](F/README-HOLD.md) |
| Space | 350 ms | [Hold Space](Space/README-HOLD.md) |
| Ctrl | 350 ms | [Hold Ctrl](Ctrl/README-HOLD.md) |
| R | 350 ms | [Hold R](R/README-HOLD.md) |
| Mouse 1 | 350 ms | [Hold Mouse 1](Mouse1/README-HOLD.md) |
| Mouse 2 | 350 ms | [Hold Mouse 2](Mouse2/README-HOLD.md) |
| Tab | 350 ms | [Hold Tab](Tab/README-HOLD.md) |
| G | Unavailable with stock binds | [G hold limits and drop blocking](G/README-HOLD.md) |
| F3 | Unavailable with stock binds | [F3 hold limits](F3/README-HOLD.md) |
| F4 | Unavailable with stock binds | [F4 hold limits](F4/README-HOLD.md) |

## Add a hold action to your plugin

Copy the [sampled button helper](SAMPLED-BUTTONS.md) and its lifecycle wiring once. In that wiring's `Load`, paste the registration from the button's Hold README. This example runs once after the server observes E down for 500 ms. Replace the chat line with your menu method.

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

Test a short tap, a long hold, and a second hold after releasing. The callback should fire once per long hold. Compare behavior with the HUD cursor visible, since client focus can affect whether the action reaches the server.

To use both modes on one button in one plugin, keep one `_sampled.Add` registration and handle both `Pressed` and `Held` in its callback. The press also fires at the start of a hold. [Press README](README-PRESS.md)
