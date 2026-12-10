# Hold Period · `buyammo2`

**Real Hold Period is unavailable with the stock binding.** Pressing the physical period key sends the one-shot `buyammo2` command. The command carries no sustained state or release. A timer started from that message would also fire after a tap. [CS2 default bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg)

**[All buttons](../README.md#button-reference)** · **[Press Period](README.md)**

## Quick start

1. **Use Press Period** if your feature should run on receipt of `buyammo2`.
2. **Choose Hold E or Hold F** if the feature needs a sustained press with stock binds.
3. **Connect and test.** Copy the selected guide's example, connect your callback, and compare a tap with a hold.

## Copy-paste example

Use the press example for the initial command and to suppress the legacy unknown-command reply while your plugin accepts it. For a timed hold, use a sampled action. [Press Period](README.md) · [Hold E](../E/README-HOLD.md) · [Hold F](../F/README-HOLD.md)

## Test it

Tap Period, then hold it. The press listener has the same initial command in both cases. For a supported hold action, check that the hold callback fires only after the configured threshold.
