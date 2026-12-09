# Hold F3 · Autobuy

**Real Hold F3 is unavailable with the stock binding.** Default F3 sends the one-shot `autobuy` command. CounterStrikeSharp can receive the command when it arrives, but it gets neither a held state nor a release. A timer started by the command would also fire after a tap. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp client-command listener](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)

Use the [Press F3 guide](README.md) for a callback on the initial command and optional suppression of stock autobuy. For real hold detection with existing stock bindings, use [Hold E](../E/README-HOLD.md), [Hold F](../F/README-HOLD.md), or another action in the [hold guide index](../README-HOLD.md).
