# Hold E — Use

The default binding is `+use`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Use`. The stock game can still use a door, pick up an item or interact with an objective. A client menu or the player's use settings may alter what reaches the pawn.

## Wait for a 500 ms hold

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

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

The callback fires once when a server tick still sees the action down at least 500 ms after the first accepted down sample. Change `HoldThreshold` to tune the delay. For repeats, set a positive `RepeatInterval` and handle `SampledButtons.Phase.Repeated`. Handle `SampledButtons.Phase.Released` for an observed key-up.

For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus. To handle immediate presses too, register this action once and check both phases in the same callback. [Press E](README.md)

## Live check

Tap E for less than 500 ms and expect no callback. Hold it past 500 ms and expect one callback. Release, then hold again to test that it re-arms. Try it away from an interactable object, then near a door or objective to verify normal use.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
