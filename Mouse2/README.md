# Mouse2 — Secondary attack

The default binding is `+attack2`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Attack2`. The sample can report Pressed, Held, Repeated and Released for a living human player. The stock effect depends on equipment. The action may scope a rifle, use a knife's secondary attack or change how a grenade is thrown. Cursor capture or a stock UI can prevent a gameplay attack level from reaching the pawn.

## Add to your existing plugin

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this C# block inside the helper's `Load` integration where it says to add buttons. The same instance can watch `Attack2` alongside other gameplay actions. Include the lifecycle listeners and call `Forget` when your HUD closes or loses focus.

```csharp
_sampled.Add(PlayerButtons.Attack2,
    input => input.Player.PrintToChat($"Attack2: {input.Phase}"),
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(350),
        RepeatInterval = TimeSpan.FromMilliseconds(250),
        Debounce = TimeSpan.FromMilliseconds(120),
    });
```

Use a positive repeat interval to receive Repeated after Held. Use `null` to disable repeats. The callback above prints each phase for testing. To handle only one phase, check `input.Phase` in your callback. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state.

## Live check

Test with a scoped weapon or a knife. Compare sampled phases to the normal action while the HUD cursor is disabled, then repeat with capture on. Input that never appears in a server sample yields no event. This snippet has no stock-action suppression.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
