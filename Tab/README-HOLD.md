# Hold Tab — Scoreboard

Run a plugin action once after the server observes the default **Tab** action held for 350 ms. The binding is `+showscores`.

**[All buttons](../README.md#button-reference)** · [Press Tab](README.md)

## Quick start

1. **Add the helper.** Copy the sampler and its lifecycle wiring into your plugin once. Use the helper's HUD cleanup steps if your menu captures the cursor. [Sampled button helper](../SAMPLED-BUTTONS.md)
2. **Register the action.** Paste the block below into `Load` after creating `_sampled`.
3. **Connect your feature.** Replace the sample chat line with your callback, then test on your server.

## Copy-paste example

```csharp
_sampled.Add(PlayerButtons.Scoreboard,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold Tab received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
    });
```

## Test it

- Tap for less than 350 ms and expect no callback. Hold past 350 ms and expect one callback. Release and hold again to test a second callback.
- Try while alive, after death and with a stock overlay open. The stock scoreboard remains available. A spectator can open it without a living-pawn sample.

This example observes `PlayerButtons.Scoreboard` on a living pawn. [Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
