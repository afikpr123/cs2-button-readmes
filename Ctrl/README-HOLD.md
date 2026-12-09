# Hold Ctrl — Crouch

Run a plugin action once after the server observes the default **Ctrl** action held for 350 ms. The binding is `+duck`.

**[All buttons](../README.md#button-reference)** · [Press Ctrl](README.md)

## Quick start

1. **Add the helper.** Copy the sampler and its lifecycle wiring into your plugin once. Use the helper's HUD cleanup steps if your menu captures the cursor. [Sampled button helper](../SAMPLED-BUTTONS.md)
2. **Register the action.** Paste the block below into `Load` after creating `_sampled`.
3. **Connect your feature.** Replace the sample chat line with your callback, then test on your server.

## Copy-paste example

```csharp
_sampled.Add(PlayerButtons.Duck,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold Ctrl received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
    });
```

## Test it

- Tap for less than 350 ms and expect no callback. Hold past 350 ms and expect one callback. Release and hold again to test a second callback.
- Compare the input with stock crouching during movement. The helper follows the action level even if movement is prevented. A toggle or remap can change that level independently of the physical key.

This example observes `PlayerButtons.Duck` on a living pawn. [Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
