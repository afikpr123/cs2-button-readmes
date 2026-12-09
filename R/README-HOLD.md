# Hold R — Reload

Run a plugin action once after the server observes the default **R** action held for 350 ms. The binding is `+reload`.

**[All buttons](../README.md#button-reference)** · [Press R](README.md)

## Quick start

1. **Add the helper.** Copy the sampler and its lifecycle wiring into your plugin once. Use the helper's HUD cleanup steps if your menu captures the cursor. [Sampled button helper](../SAMPLED-BUTTONS.md)
2. **Register the action.** Paste the block below into `Load` after creating `_sampled`.
3. **Connect your feature.** Replace the sample chat line with your callback, then test on your server.

## Copy-paste example

```csharp
_sampled.Add(PlayerButtons.Reload,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold R received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
    });
```

## Test it

- Tap for less than 350 ms and expect no callback. Hold past 350 ms and expect one callback. Release and hold again to test a second callback.
- Try with a partial magazine and a full one. The snippet observes Reload input. The game still decides whether the weapon reloads.

This example observes `PlayerButtons.Reload` on a living pawn. [Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
