# Press Mouse1 — Primary attack

The default binding is `+attack`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Attack`. Primary attack still reaches gameplay and can fire a weapon or activate equipment. The sampled phase cannot cancel a shot. With `custom_hud_layout` cursor capture, a layout button click can take a separate route and the gameplay attack bit may be absent.

## Add to your existing plugin

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Attack, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press Mouse1 received.");
});
```

The callback fires on the first accepted down sample. Both a tap and the start of a hold can trigger it. A tap entirely between server samples can be missed. For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus.

To wait for a hold, use the companion sample. To handle both phases, register this action once and check both phases in the same callback. [Hold Mouse1](README-HOLD.md)

## Live check

Tap Mouse1 and expect one callback if the press is sampled. Release, press again and keep holding. Expect one callback from that stroke. Test with an equipped weapon and compare HUD cursor capture on and off. Use `OnCustomHudClicked` for clicks on HUD buttons.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
