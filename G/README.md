# Press G · Drop

Open your menu or run another plugin action when a player presses default G. On the verified Linux build, the example blocks the server-side weapon drop as soon as your plugin accepts the action.

**[All buttons](../README.md#button-reference)** · **[Hold G](README-HOLD.md)**

## Quick start

1. **Copy the helpers.** Add the common [InputPulses.cs](../README.md#add-the-press-helper-for-f3-f4-or-g) once. Expand the native helper below and paste it after your plugin class. Use a single G hook per server.
2. **Register G.** Add the plugin members below. In `Load`, attach the pulse helper and call `InstallGInput()`. In `Unload`, call `RemoveGInput()` before stopping the pulse helper.
3. **Connect your menu.** Replace the chat message in `OnGPressed` with your menu action. Make `CaptureG` return `false` whenever CS2 should handle the drop normally.

## Copy-paste example

Merge these imports at the top of your plugin file. Add the field `private readonly InputPulses _inputPulses = new();` once inside the plugin class if you have not already added it.

```csharp
using System;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Security.Cryptography;
using CounterStrikeSharp.API.Core;
using CounterStrikeSharp.API.Modules.Memory;
using CounterStrikeSharp.API.Modules.Memory.DynamicFunctions;
using Microsoft.Extensions.Logging;
```

Add these members inside your existing `BasePlugin` subclass. In `Load`, call `_inputPulses.Attach(this)` once and then `InstallGInput()`. In `Unload`, call `RemoveGInput()` before `_inputPulses.Stop()`. Use the same cleanup around any reload that replaces your capture settings.

```csharp
private GDropHook? _gDropHook;

private void InstallGInput()
{
    if (_gDropHook is not null)
        return;

    _gDropHook = GDropHook.TryInstall(
        player => _inputPulses.TryQueue(player, "G", CaptureG, OnGPressed), Logger);

    if (_gDropHook is not null)
        RegisterListener<Listeners.OnTick>(ReportGHookError);
}

private void RemoveGInput()
{
    if (_gDropHook is not { } hook)
        return;

    _gDropHook = null;
    try
    {
        hook.Dispose();
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "G/drop unhook failed. Restart the server before installing it again.");
    }
    finally
    {
        RemoveListener<Listeners.OnTick>(ReportGHookError);
    }
}

private void ReportGHookError()
{
    if (_gDropHook?.TakeError() is { } error)
        Logger.LogWarning(error, "G/drop input was skipped after an error.");
}

private static bool CaptureG(CCSPlayerController player) => player.PawnIsAlive;

private static void OnGPressed(CCSPlayerController player)
{
    player.PrintToChat("G/drop received.");
}
```

The sample owns G for living players. Keep `CaptureG` limited to side-effect-free state and permission checks. Put your actual menu action in `OnGPressed`, which runs on a server tick.

<details>
<summary>Show the copy-paste Linux G hook</summary>

Paste this class after your plugin class in the same namespace. The helper keeps the delegate alive until native unhook succeeds and prevents a second pasted copy from attaching in the same process.

```csharp
internal sealed class GDropHook : IDisposable
{
    private const string OwnerKey = "CS2.ButtonReadmes.GDropHook.Owner";
    private const string BinarySha256 =
        "39A9BD7851E719CB55035AD29DE597E8001A25249AB3CA8F484534873AF9D0ED";
    private const string Signature =
        "55 48 89 E5 41 57 41 56 41 55 49 89 F5 41 54 49 89 FC 53 48 83 EC 28 48 8D 05 8A A4 44 01 48 8B 00";
    private const string ModuleSuffix = "/csgo/bin/linuxsteamrt64/libserver.so";
    private const int BuildIdNoteOffset = 0x2A8;
    private static readonly byte[] BuildIdNote = Convert.FromHexString(
        "040000001400000003000000474E5500D8713DFB1D58DBE9A7B47AE7A16410EF5351FC34");

    private readonly MemoryFunctionVoid<nint, nint> _function;
    private readonly Func<DynamicHook, HookResult> _callback;
    private readonly FunctionReference _reference;
    private Func<CCSPlayerController, bool>? _tryQueue;
    private Exception? _lastError;
    private bool _attached;
    private bool _released;

    private GDropHook(MemoryFunctionVoid<nint, nint> function)
    {
        _function = function;
        _callback = OnDrop;
        _reference = FunctionReference.Create(_callback);
    }

    public static GDropHook? TryInstall(Func<CCSPlayerController, bool> tryQueue, ILogger logger)
    {
        if (!OperatingSystem.IsLinux() || RuntimeInformation.ProcessArchitecture != Architecture.X64)
        {
            logger.LogInformation("G/drop capture requires the verified Linux x64 server build.");
            return null;
        }

        GDropHook? hook = null;
        try
        {
            lock (AppDomain.CurrentDomain)
            {
                if (AppDomain.CurrentDomain.GetData(OwnerKey) is not null)
                {
                    logger.LogWarning("Another copy of the G/drop helper already owns the hook.");
                    return null;
                }

                if (!MatchesVerifiedServer())
                {
                    logger.LogWarning("G/drop capture skipped because this Linux server build is unverified.");
                    return null;
                }

                var function = new MemoryFunctionVoid<nint, nint>(Signature);
                if (function.Handle == nint.Zero)
                {
                    logger.LogWarning("G/drop capture skipped because the verified entry did not resolve.");
                    return null;
                }

                hook = new GDropHook(function);
                AppDomain.CurrentDomain.SetData(OwnerKey, hook);
            }

            hook._attached = true;
            hook._function.Hook(hook._callback, HookMode.Pre);
            hook._tryQueue = tryQueue;
            logger.LogInformation("G/drop capture enabled for Linux build 27215354.");
            return hook;
        }
        catch (Exception ex)
        {
            try
            {
                hook?.Dispose();
            }
            catch (Exception cleanupError)
            {
                logger.LogError(cleanupError, "G/drop cleanup failed. Restart the server before retrying.");
            }

            logger.LogWarning(ex, "G/drop capture could not start.");
            return null;
        }
    }

    private static bool MatchesVerifiedServer()
    {
        using var binary = File.OpenRead(Addresses.ServerPath);
        if (binary.Length != 41_630_264 || Convert.ToHexString(SHA256.HashData(binary)) != BinarySha256)
            return false;

        long? noteAddress = null;
        foreach (var line in File.ReadLines("/proc/self/maps"))
        {
            if (line.EndsWith(ModuleSuffix + " (deleted)", StringComparison.Ordinal))
                return false;
            if (!line.EndsWith(ModuleSuffix, StringComparison.Ordinal))
                continue;

            var fields = line.Split(' ', 6, StringSplitOptions.RemoveEmptyEntries);
            if (fields.Length != 6 || fields[2] != "00000000")
                continue;

            var range = fields[0].Split('-', 2);
            if (noteAddress is not null || range.Length != 2 || !fields[1].StartsWith('r') ||
                !long.TryParse(range[0], NumberStyles.HexNumber, CultureInfo.InvariantCulture, out var start) ||
                !long.TryParse(range[1], NumberStyles.HexNumber, CultureInfo.InvariantCulture, out var end) ||
                start <= 0 || end <= start || end - start < BuildIdNoteOffset + BuildIdNote.Length)
                return false;

            noteAddress = start + BuildIdNoteOffset;
        }

        if (noteAddress is not { } address)
            return false;

        using var memory = File.OpenHandle("/proc/self/mem", FileMode.Open, FileAccess.Read);
        Span<byte> actualNote = stackalloc byte[BuildIdNote.Length];
        return RandomAccess.Read(memory, actualNote, address) == actualNote.Length &&
               actualNote.SequenceEqual(BuildIdNote);
    }

    private HookResult OnDrop(DynamicHook hook)
    {
        if (_tryQueue is not { } tryQueue)
            return HookResult.Continue;

        try
        {
            var address = hook.GetParam<nint>(0);
            if (address == nint.Zero)
                return HookResult.Continue;

            var pawn = new CCSPlayerPawn(address);
            var player = pawn.IsValid ? pawn.Controller.Value?.As<CCSPlayerController>() : null;
            if (player is not { IsValid: true, IsBot: false, PawnIsAlive: true } ||
                player.PlayerPawn.Value is not { IsValid: true } currentPawn || currentPawn.Handle != address)
                return HookResult.Continue;

            // Handled skips the original server weapon-drop handler.
            return tryQueue(player) ? HookResult.Handled : HookResult.Continue;
        }
        catch (Exception ex)
        {
            _lastError = ex;
            return HookResult.Continue;
        }
    }

    public Exception? TakeError()
    {
        var error = _lastError;
        _lastError = null;
        return error;
    }

    public void Dispose()
    {
        _tryQueue = null;
        _lastError = null;
        if (_released)
            return;

        // If unhook throws, retain the inert delegate and ownership until a restart.
        if (_attached)
        {
            _function.Unhook(_callback, HookMode.Pre);
            _attached = false;
        }

        FunctionReference.Remove(_reference.Identifier);
        _released = true;
        lock (AppDomain.CurrentDomain)
        {
            if (ReferenceEquals(AppDomain.CurrentDomain.GetData(OwnerKey), this))
                AppDomain.CurrentDomain.SetData(OwnerKey, null);
        }
    }
}
```

</details>

## Test it

- On a Linux test server, tap G and then hold it with an equipped rifle. With capture enabled, expect the same initial callback and verify the weapon stays in server inventory. The client may briefly show its predicted drop.
- Disable capture and verify the rifle drops normally. Repeat inside and outside a buy zone. Check knife-only and no-equipped-weapon cases, death, reconnect, round restart, and plugin reload.

This route was checked statically against CS2 1.42.0.1 on Linux x64, Steam build `27215354`, depot `2347773`, manifest `3928186611856118819`. The hook follows the player's `drop` action, including if they have rebound it. This helper applies to the verified Linux build. Live Linux input remains untested. [Linux depot manifests](https://steamdb.info/depot/2347773/manifests/)

<details>
<summary>Show the verified drop route</summary>

The stock client sends a predicted `drop` string before checking its weapon or buy zone. The predicted and ordinary textual command paths converge at the Linux manual-drop entry, which accepts `void(CCSPlayerPawn*, const CCommand*)` and starts at ELF virtual address `0x1590AC0`. The pre-hook returns `HookResult.Handled` before weapon services run. The helper checks the loaded GNU Build ID `d8713dfb1d58dbe9a7b47ae7a16410ef5351fc34` and the on-disk SHA-256 before installation. A newer build needs its own static verification. [Default CS2 bindings](https://github.com/SteamTracking/GameTracking-CS2/blob/master/game/csgo/cfg/user_keys_default.vcfg) · [Prediction message schema](https://github.com/SteamTracking/GameTracking-CS2/blob/master/Protobufs/netmessages.proto) · [CounterStrikeSharp client-command dispatch](https://github.com/roflmuffin/CounterStrikeSharp/blob/v1.0.376/src/core/managers/player_manager.cpp)

</details>
