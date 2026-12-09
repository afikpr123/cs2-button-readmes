# Hold F — Inspect

The default binding is `+lookatweapon`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Inspect`. The flag maps to the engine's `IN_LOOK_AT_WEAPON` at bit 35. Stock weapon inspection may still play. A client menu or the current equipment can affect what input reaches the server.

## Wait for a 550 ms hold

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Inspect,
    input =>
    {
        if (input.Phase == SampledButtons.Phase.Held)
            input.Player.PrintToChat("Hold F received.");
    },
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(550),
    });
```

The callback fires once when a server tick still sees the action down at least 550 ms after the first accepted down sample. Change `HoldThreshold` to tune the delay. For repeats, set a positive `RepeatInterval` and handle `SampledButtons.Phase.Repeated`. Handle `SampledButtons.Phase.Released` for an observed key-up.

For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus. To handle immediate presses too, register this action once and check both phases in the same callback. [Press F](README.md)

## Live check

Tap F for less than 550 ms and expect no callback. Hold it past 550 ms and expect one callback. Release, then hold again to test that it re-arms. Equip a weapon that supports inspect. Repeat while your HUD captures the cursor and check stock inspect separately.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
