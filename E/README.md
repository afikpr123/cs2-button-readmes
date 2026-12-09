# E — Use

The default binding is `+use`. CounterStrikeSharp exposes its sampled action level as `PlayerButtons.Use`. You can handle the initial press or wait for a hold. The stock game can still use a door, pick up an item or interact with an objective. A client menu or the player's use settings may alter what reaches the pawn.

## Hold E for 500 ms

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this block inside your plugin's `Load` where the helper shows you to add buttons. Replace the chat line with your existing menu method. The callback fires once on the first server tick that still sees E down after 500 ms. A short tap leaves the menu closed. Releasing E and holding it again can trigger another callback.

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

To handle a press as well, add a separate `SampledButtons.Phase.Pressed` branch inside the same callback. Pressed fires immediately at the start of a tap or hold. Handle `Released` for key-up, or set a positive `RepeatInterval` and handle `Repeated` for callbacks during a sustained hold. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when your HUD closes or loses focus.

## Live check

Tap E away from an interactable object. Expect no menu callback. Hold E for at least 500 ms and keep holding. Expect one callback. Release and hold again to test that it re-arms. Repeat near a door or objective to confirm normal use still works.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
