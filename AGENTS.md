# CS2 Button Input Guides

This repository contains C# snippets for CounterStrikeSharp plugins on CS2 dedicated servers. The snippets follow the player's existing binds. The server sees game actions, so a stock key's label is shorthand for its usual action.

## Choose the guide

- Start with the [button reference](README.md#button-reference). Select the [press example](README-PRESS.md) or [hold example](README-HOLD.md) for the requested action.
- E, F, Space, Ctrl, R, Mouse 1, Mouse 2, and Tab use the [sampled button helper](SAMPLED-BUTTONS.md) for press and hold detection. Normal game actions still run.
- F3 (`autobuy`), F4 (`rebuy`), comma (`buyammo1`), and period (`buyammo2`) use the [press queue](README.md#add-the-press-helper-for-f3-f4-or-g) with CounterStrikeSharp pre-command listeners. These commands carry one-shot input. Comma and period do not report a separate Shift, hold, or release signal.
- G uses the [Linux drop pre-hook](G/README.md) with the same press queue. The example can block the server-side weapon drop when the plugin accepts the press. The stock drop route has no hold or release signal. Use the documented binary check to gate the hook.
- The guide set covers the actions in the button reference. Number keys 1–9, X, F1, F2, and F5 are outside its scope.

## Integrate the snippet

Copy the relevant helper and merge the example into the existing `BasePlugin` lifecycle. Keep one instance of each helper per plugin. Follow the guide's cleanup when menu focus or player state changes and when the plugin unloads. Preserve the player's binds and server buy rules.

## Read the verification notes

The snippets compiled with .NET 10 and CounterStrikeSharp API 1.0.376 and 1.0.380. A live session confirmed receipt of `buyammo1` and `buyammo2` by the server. Their plugin callbacks still need a live check. F3, F4, and G were verified by static analysis. The G hook is specific to the verified Linux x64 CS2 1.42.0.1 server binary, Steam build `27215354`.
