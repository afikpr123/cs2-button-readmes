# E — Use

The default binding is `+use`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Use`. The sample can report Pressed, Held, Repeated and Released for a living human player. Use this route for an E tap or hold while a living player is in normal gameplay. The stock game can still use a door, pick up an item or interact with an objective. A client menu or the player's use settings may alter what reaches the pawn.

## Add to your existing plugin

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this C# block inside the helper's `Load` integration where it says to add buttons. The same instance can watch `Use` alongside other gameplay actions. Include the lifecycle listeners and call `Forget` when your HUD closes or loses focus.

```csharp
_sampled.Add(PlayerButtons.Use,
    input => input.Player.PrintToChat($"Use: {input.Phase}"),
    timing: new SampledButtons.Timing
    {
        HoldThreshold = TimeSpan.FromMilliseconds(500),
        RepeatInterval = TimeSpan.FromMilliseconds(250),
        Debounce = TimeSpan.FromMilliseconds(120),
    });
```

Use a positive repeat interval to receive Repeated after Held. Use `null` to disable repeats. The callback above prints each phase for testing. To handle only one phase, check `input.Phase` in your callback. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state.

## Live check

Try a tap away from an interactable object, then a hold longer than 500 ms. Repeat near a door or objective and check the stock interaction separately. Input that never appears in a server sample yields no event. This snippet has no stock-action suppression.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
