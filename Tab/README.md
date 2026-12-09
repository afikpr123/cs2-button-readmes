# Tab — Scoreboard

The default binding is `+showscores`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Scoreboard`. The sample can report Pressed, Held, Repeated and Released for a living human player. The scoreboard action uses engine bit 33. Stock scoreboard visibility and UI focus still apply. The helper only reports the action on a living pawn, so the scoreboard can appear for a spectator even though this snippet reports no input.

## Add to your existing plugin

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this C# block inside the helper's `Load` integration where it says to add buttons. The same instance can watch `Scoreboard` alongside other gameplay actions. Include the lifecycle listeners and call `Forget` when your HUD closes or loses focus.

```csharp
_sampled.Add(PlayerButtons.Scoreboard,
    input => input.Player.PrintToChat($"Scoreboard: {input.Phase}"),
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
        RepeatInterval = TimeSpan.FromMilliseconds(250),
        Debounce = TimeSpan.FromMilliseconds(120),
    });
```

Use a positive repeat interval to receive Repeated after Held. Use `null` to disable repeats. The callback above prints each phase for testing. To handle only one phase, check `input.Phase` in your callback. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state.

## Live check

Test a tap and hold while alive, then compare with the scoreboard open, after death and while a stock overlay owns input. Input that never appears in a server sample yields no event. This snippet has no stock-action suppression.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
