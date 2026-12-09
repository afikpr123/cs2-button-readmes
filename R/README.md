# Press R — Reload

The default binding is `+reload`. CounterStrikeSharp 1.0.376 exposes its sampled action level as `PlayerButtons.Reload`. Reload input and completion of a reload are separate signals. The helper observes the Reload action level. The weapon may still reload normally when it can.

## Add to your existing plugin

Copy the shared helper once, then put this block in the `Load` integration in your existing plugin. Replace the chat line with your callback. [Sampled button helper](../SAMPLED-BUTTONS.md)

```csharp
_sampled.Add(PlayerButtons.Reload, input =>
{
    if (input.Phase == SampledButtons.Phase.Pressed)
        input.Player.PrintToChat("Press R received.");
});
```

The callback fires on the first accepted down sample. Both a tap and the start of a hold can trigger it. A tap entirely between server samples can be missed. For a HUD-only action, pass the optional `enabled` predicate using the HUD's actual open and focused state. Call `_sampled.Forget(player.Slot)` when the HUD closes or loses focus.

To wait for a hold, use the companion sample. To handle both phases, register this action once and check both phases in the same callback. [Hold R](README-HOLD.md)

## Live check

Tap R and expect one callback if the press is sampled. Release, press again and keep holding. Expect one callback from that stroke. Try it with an empty or partial magazine, then with a full magazine. Check the callback and weapon behavior separately.

[Default client bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp 1.0.376 button flags](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/managed/CounterStrikeSharp.API/PlayerButtons.cs)
