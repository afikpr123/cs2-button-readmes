# Hold G · Drop

**Real Hold G is unavailable with the stock binding.** A tap and the start of a hold both send `drop`. The server receives neither a held state nor a key-up event for this command. Starting a timer after `drop` would fire after a tap as well. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [Prediction message schema](https://github.com/SteamTracking/GameTracking-CS2/blob/master/Protobufs/netmessages.proto)

The [Press G guide](README.md) hooks the initial `drop` command on the verified Linux x64 build. When the plugin owns the action, the pre-hook stops the server-side weapon drop at that point, even if the player keeps holding G. The client may briefly show its predicted drop. This route was statically verified and awaits a live Linux test.

A tap-to-drop and hold-to-open gesture needs a client input source that reports both key-down and key-up. For a real hold with existing stock bindings, use [Hold E](../E/README-HOLD.md) or [Hold F](../F/README-HOLD.md). See the [hold guide index](../README-HOLD.md) for other actions.
