# Hold Mouse1 — Primary attack

The default binding is `+attack`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Attack`. Primary attack still reaches gameplay and can fire a weapon or activate equipment. The sampled phase cannot cancel a shot. With `custom_hud_layout` cursor capture, a layout button click can take a separate route and the gameplay attack bit may be absent.

## Wait for a 350 ms hold

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Attack,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold Mouse1 received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
    });
```

The callback fires once when a server tick still sees the action down at least 350 ms after the first accepted down sample. Change `HoldThreshold` to tune the delay. For repeats, set a positive `RepeatInterval` and handle `SampledButtons.Phase.Repeated`. Handle `SampledButtons.Phase.Released` for an observed key-up.

For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus. To handle immediate presses too, register this action once and check both phases in the same callback. [Press Mouse1](README.md)

## Live check

Tap Mouse1 for less than 350 ms and expect no callback. Hold it past 350 ms and expect one callback. Release, then hold again to test that it re-arms. Test with an equipped weapon and compare HUD cursor capture on and off. Use `OnCustomHudClicked` for clicks on HUD buttons.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
