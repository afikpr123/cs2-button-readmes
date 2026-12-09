# Press F — Inspect

The default binding is `+lookatweapon`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Inspect`. The flag maps to the engine's `IN_LOOK_AT_WEAPON` at bit 35. Stock weapon inspection may still play. A client menu or the current equipment can affect what input reaches the server.

## Add to your existing plugin

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Inspect, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press F received.");
});
```

The callback fires on the first accepted down sample. Both a tap and the start of a hold can trigger it. A tap entirely between server samples can be missed. For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus.

To wait for a hold, use the companion sample. To handle both phases, register this action once and check both phases in the same callback. [Hold F](README-HOLD.md)

## Live check

Tap F and expect one callback if the press is sampled. Release, press again and keep holding. Expect one callback from that stroke. Equip a weapon that supports inspect. Repeat while your HUD captures the cursor and check stock inspect separately.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
