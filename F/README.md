# F — Inspect

The default binding is `+lookatweapon`. CounterStrikeSharp exposes its sampled action level as `PlayerButtons.Inspect`. You can handle the initial press or wait for a hold. The flag maps to the engine's `IN_LOOK_AT_WEAPON` at bit 35. Stock weapon inspection may still play. A client menu or the current equipment can affect what input reaches the server.

## Hold F for 550 ms

Copy [the sampled button helper](../SAMPLED-BUTTONS.md) once, then put this block inside your plugin's `Load` where the helper shows you to add buttons. Replace the chat line with your existing menu method. The callback fires once on the first server tick that still sees F down after 550 ms. A short tap leaves the menu closed. Releasing F and holding it again can trigger another callback.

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

To handle a press as well, add a separate `SampledButtons.Phase.Pressed` branch inside the same callback. Pressed fires immediately at the start of a tap or hold. Handle `Released` for key-up, or set a positive `RepeatInterval` and handle `Repeated` for callbacks during a sustained hold. For a HUD-specific action, pass the optional `enabled` predicate based on the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when your HUD closes or loses focus.

## Live check

Equip a weapon that supports inspect. Tap F and expect no menu callback. Hold F for at least 550 ms and expect one callback. Release and hold again to test that it re-arms. Compare the result while your HUD captures the cursor, and check that stock inspect still runs when the game receives it.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
