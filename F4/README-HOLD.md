# Hold F4 · Rebuy

**Real Hold F4 is unavailable with the stock binding.** Default F4 sends the one-shot `rebuy` command. The pre-listener receives the command without a continuing state or key-up event. Even when an incoming `rebuy` command is observed, there is no way to tell from it how long the key stayed down. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp client-command listener](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)

Use the [Press F4 guide](README.md) for a callback on the initial command and optional suppression of stock rebuy. For real hold detection with existing stock bindings, use [Hold E](../E/README-HOLD.md), [Hold F](../F/README-HOLD.md), or another action in the [hold guide index](../README-HOLD.md).
