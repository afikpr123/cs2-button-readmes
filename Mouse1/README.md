# Press Mouse 1 — Primary attack

Run a plugin action on the first sampled **Mouse 1** press. The default binding is `+attack`.

**[All buttons](../README.md#button-reference)** · [Hold Mouse 1](README-HOLD.md)

## Quick start

1. **Add the helper.** Copy the sampler and its lifecycle wiring into your plugin once. Use the helper's HUD cleanup steps if your menu captures the cursor. [Sampled button helper](../SAMPLED-BUTTONS.md)
2. **Register the action.** Paste the block below into `Load` after creating `_sampled`.
3. **Connect your feature.** Replace the sample chat line with your callback, then test on your server.

## Copy-paste example

```csharp
_sampled.Add(PlayerButtons.Attack, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press Mouse 1 received.");
});
```

## Test it

- Tap and expect one callback if the server samples the press. Release, then press again and keep holding. Expect one callback for that press. A tap entirely between ticks can be missed.
- Test with and without HUD cursor capture. Stock primary attack can still fire a weapon. A HUD button click follows `OnCustomHudClicked` and may arrive without the gameplay attack bit.

This example observes `PlayerButtons.Attack` on a living pawn. [Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
