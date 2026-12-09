# Hold Tab — Scoreboard

The default binding is `+showscores`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Scoreboard`. The scoreboard action uses engine bit 33. Stock scoreboard visibility and UI focus still apply. The helper only reports the action on a living pawn, so the scoreboard can appear for a spectator even though this snippet reports no input.

## Wait for a 350 ms hold

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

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

The callback fires once when a server tick still sees the action down at least 350 ms after the first accepted down sample. Change `HoldThreshold` to tune the delay. For repeats, set a positive `RepeatInterval` and handle `SampledButtons.Phase.Repeated`. Handle `SampledButtons.Phase.Released` for an observed key-up.

For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus. To handle immediate presses too, register this action once and check both phases in the same callback. [Press Tab](README.md)

## Live check

Tap Tab for less than 350 ms and expect no callback. Hold it past 350 ms and expect one callback. Release, then hold again to test that it re-arms. Try it while alive, after death and while a stock overlay owns input.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
