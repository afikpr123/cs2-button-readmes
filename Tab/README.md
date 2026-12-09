# Press Tab — Scoreboard

The default binding is `+showscores`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Scoreboard`. The scoreboard action uses engine bit 33. Stock scoreboard visibility and UI focus still apply. The helper only reports the action on a living pawn, so the scoreboard can appear for a spectator even though this snippet reports no input.

## Add to your existing plugin

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Scoreboard, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press Tab received.");
});
```

The callback fires on the first accepted down sample. Both a tap and the start of a hold can trigger it. A tap entirely between server samples can be missed. For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus.

To wait for a hold, use the companion sample. To handle both phases, register this action once and check both phases in the same callback. [Hold Tab](README-HOLD.md)

## Live check

Tap Tab and expect one callback if the press is sampled. Release, press again and keep holding. Expect one callback from that stroke. Try it while alive, after death and while a stock overlay owns input.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
