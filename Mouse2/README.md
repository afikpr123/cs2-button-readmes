# Press Mouse 2 — Secondary attack

Run a plugin action on the first sampled **Mouse 2** press. The default binding is `+attack2`.

**[All buttons](../README.md#button-reference)** · [Hold Mouse 2](README-HOLD.md)

## Quick start

1. **Add the helper.** Copy the sampler and its lifecycle wiring into your plugin once. Use the helper's HUD cleanup steps if your menu captures the cursor. [Sampled button helper](../SAMPLED-BUTTONS.md)
2. **Register the action.** Paste the block below into `Load` after creating `_sampled`.
3. **Connect your feature.** Replace the sample chat line with your callback, then test on your server.

## Copy-paste example

```csharp
_sampled.Add(PlayerButtons.Attack2, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press Mouse 2 received.");
});
```

## Test it

- Tap and expect one callback if the server samples the press. Release, then press again and keep holding. Expect one callback for that press. A tap entirely between ticks can be missed.
- Try a scoped weapon or a knife, with and without HUD cursor capture. Stock secondary attack stays active. A stock UI or HUD cursor can change what the pawn receives.

This example observes `PlayerButtons.Attack2` on a living pawn. [Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
