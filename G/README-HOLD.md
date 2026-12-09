# Hold G · Drop

Use G for a press shortcut. **Real Hold G is unavailable with the stock binding.** A tap and the start of a hold both send `drop`, and the server gets no held state or release. A timer started by `drop` would also fire after a tap. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [Prediction message schema](https://github.com/SteamTracking/GameTracking-CS2/blob/master/Protobufs/netmessages.proto)

**[All buttons](../README.md#button-reference)** · **[Press G](README.md)**

## Quick start

1. **Use Press G** if you want the initial `drop` command to open your menu and block the stock drop.
2. **Choose Hold E or Hold F** if your menu should open only after the player keeps the key down.
3. **Connect and test.** Copy the guide's example, connect your menu callback, and try both a tap and a hold.

## Copy-paste example

Use [Press G](README.md) for the guarded Linux hook, or [Hold E](../E/README-HOLD.md) or [Hold F](../F/README-HOLD.md) for a hold with stock binds. Tap-to-drop and hold-to-open on the same key would require a client input source that reports both key-down and key-up.

## Test it

With the Press G example active, tap G and then hold it. Both should trigger the same initial callback and stop the server-side drop as soon as the plugin accepts the command, even if G stays down. The client may briefly display its predicted drop. Live Linux input remains untested.
