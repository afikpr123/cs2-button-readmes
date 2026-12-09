# F — Inspect

The default binding is `+lookatweapon`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Inspect`. The sample can report Pressed, Held, Repeated and Released for a living human player. The managed flag is `Inspect`, which is the engine's `IN_LOOK_AT_WEAPON` at bit 35. Stock weapon inspection may still play. Verify the action with an ordinary inspectable weapon and compare other equipment or a stock overlay before relying on the input in a particular mode.

## Add to your existing plugin

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this C# block inside the helper's `Load` integration where it says to add buttons. The same instance can watch `Inspect` alongside other gameplay actions. Include the lifecycle listeners and call `Forget` when your HUD closes or loses focus.

```csharp
_sampled.Add(PlayerButtons.Inspect,
    input => input.Player.PrintToChat($"Inspect: {input.Phase}"),
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(550),
        RepeatInterval = TimeSpan.FromMilliseconds(250),
        Debounce = TimeSpan.FromMilliseconds(120),
    });
```

Use a positive repeat interval to receive Repeated after Held. Use `null` to disable repeats. The callback above prints each phase for testing. To handle only one phase, check `input.Phase` in your callback. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state.

## Live check

Equip a weapon that supports inspect. Test a tap, a hold longer than 550 ms, and release with normal gameplay focus. Compare the result while your HUD captures the cursor. Input that never appears in a server sample yields no event. This snippet has no stock-action suppression.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
