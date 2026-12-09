# Hold F3 · Autobuy

Use F3 for a press shortcut. **Real Hold F3 is unavailable with the stock binding.** Default F3 sends the one-shot `autobuy` command. The server gets no held state or release, so a timer started by the command would also fire after a tap. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [CounterStrikeSharp client-command listener](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)

**[All buttons](../README.md#button-reference)** · **[Press F3](README.md)**

## Quick start

1. **Use Press F3** for an action that should run when `autobuy` arrives.
2. **Choose Hold E or Hold F** when your feature needs a sustained press with stock binds.
3. **Connect and test.** Copy the guide's example, connect your menu callback, and try both a tap and a hold.

## Copy-paste example

Use [Press F3](README.md) for a callback on the initial command and optional autobuy suppression. Use [Hold E](../E/README-HOLD.md) or [Hold F](../F/README-HOLD.md) for a timed hold.

## Test it

With the Press F3 example active, tap F3 and then hold it. Both should fire the same initial callback without waiting for release. With a supported hold example, tap its key and check that the callback fires only when you hold past its threshold.
