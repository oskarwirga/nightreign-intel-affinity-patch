# Nightreign Intel Hybrid CPU Stutter Fix

**A targeted stutter fix for certain Intel hybrid-CPU systems.**

Nightreign can explicitly restrict an engine worker named
`EWP_LOW_Single_Clus1` to logical CPUs 1–3 (`0xE`). On the affected Intel Core
Ultra system used to develop this mod, that worker experienced ready-to-run
delays as high as 60.887 ms and caused visible stalls during effects,
destruction, and rapid traversal.

This DLL waits for that exact worker to be named, queries Nightreign’s current
process-affinity mask, and restores **only that thread** to the full mask
available to the process.

It does not disable E-cores, permanently disable CPU 0, change the whole
process mask, hard-code a particular CPU count, or patch the game executable
on disk.

## Is this mod for me?

This mod is worth trying if:

- you use an Intel CPU with P-cores/E-cores or another heterogeneous layout;
- Nightreign stutters despite adequate hardware and regardless of graphics or
  FPS settings;
- the stalls are obvious during Ashes of War, breaking objects, or moving
  quickly through the map; or
- toggling the game’s process affinity off and back on **after launch** makes
  the stutter disappear.

This is **not** a universal shader-stutter or low-FPS fix. It will not solve
every driver, GPU, storage, thermal, or mod-related problem.

## What it changes

The mod targets one exact event:

```text
SetThreadDescription(..., "EWP_LOW_Single_Clus1")
```

After the original Windows call succeeds, the DLL:

1. reads Nightreign’s current process-affinity mask;
2. applies that mask to the named worker with `SetThreadAffinityMask`; and
3. preserves the original API result and caller-visible last error.

Every other engine affinity decision is left alone.

The live validation log on the development machine recorded:

```text
Previous worker mask: 0xE
Current process mask:  0xFFFF
Applied worker mask:   0xFFFF
Correction result:     Success
Failed corrections:    0
Logger drops:           0
```

## Requirements

- 64-bit Windows
- Elden Ring Nightreign
- An early native-DLL loader
- An offline/modded launch

This release was developed and tested with:

- Nightreign 1.3.3.0
- Intel Core Ultra 9 285H
- Mod Engine 3 early native loading
- Seamless Co-op, Nightreign FPS/FOV, UltrawideFix, and an asset package loaded
  alongside it

Those other mods are **not dependencies**.

Other Intel hybrid CPUs may exhibit the same engine-affinity problem, but they
have not all been tested. Do not interpret “Intel CPU fix” as a claim that
every Intel system needs this mod.

## Installation with Mod Engine 3

1. Close Nightreign and ME3 Manager.
2. Create this directory under your ME3 profiles folder:

   ```text
   me3/config/profiles/nightreign-mods/NightreignAffinityFix/
   ```

3. Copy `NightreignAffinityFix.dll` into that directory.
4. Open the `.me3` profile you use for modded Nightreign and add this native
   entry **before your other native DLLs**:

   ```toml
   [[natives]]
   path = "nightreign-mods/NightreignAffinityFix/NightreignAffinityFix.dll"
   load_early = true
   ```

5. Make sure the profile remains offline:

   ```toml
   start_online = false
   ```

6. Launch Nightreign through ME3.

Do not co-load the separate diagnostic observer
`NightreignAffinityTrace.dll`; both DLLs hook the same API path, and the fix
already contains the logging needed to verify its correction.

If you use Process Lasso, remove any persistent Nightreign affinity rule while
testing this mod. A startup process rule cannot prevent the later per-thread
mask that this DLL targets.

## Verifying that it worked

The DLL writes a log beside itself:

```text
NightreignAffinityFix-<process-id>.jsonl
```

Search it for:

```text
"api":"targeted_fix"
```

A successful record should show:

- `description` = `EWP_LOW_Single_Clus1`
- `result0` = the previous mask, commonly `0xE` on the affected configuration
- `arg0` = the queried process mask
- `arg1` = the applied mask, equal to `arg0`
- `result1` = `0x1`

The final `stats` record should report one successful correction and zero
failed corrections. You may delete old JSONL logs while the game is closed.

## Uninstallation

1. Close Nightreign and your mod manager.
2. Remove the `[[natives]]` entry from your ME3 profile.
3. Delete the `NightreignAffinityFix` folder.

The DLL makes no permanent system changes and does not modify
`nightreign.exe` on disk.

## Compatibility and limitations

- Tested only with an offline/modded launch. Do not use it through the official
  anti-cheat path.
- The DLL is an unsigned x64 native binary.
- It fixes one confirmed worker-affinity failure. Unrelated stutters can remain.
- The exact worker-name trigger is more update-resistant than a fixed address,
  but a future Nightreign update may rename the worker or change its startup
  sequence.
- The mod applies its correction on any machine where Nightreign creates the
  exact target worker. Install it only if you reproduce the relevant symptom.

## Technical evidence

The diagnosis was established in three stages:

1. ETW showed `EWP_LOW_Single_Clus1` confined to CPUs 1–3 with a 60.887 ms
   maximum ready delay. After an in-session affinity reset, its maximum fell
   to 1.751 ms with no delays at or above 5 ms in the stable comparison window.
2. An observe-only API trace proved that `nightreign.exe` itself called
   `SetThreadAffinityMask(..., 0xE)` and named the same thread about two
   milliseconds later.
3. Unit, mutation, IAT-integration, and live-game tests proved that the fix
   restores only the target thread, preserves the process and non-target
   threads, and rejects a deliberately incorrect `0xE` correction.

Windows affinity semantics are documented by Microsoft:

- [SetThreadAffinityMask](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadaffinitymask)
- [SetProcessAffinityMask](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setprocessaffinitymask)
- [SYSTEM_CPU_SET_INFORMATION](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-system_cpu_set_information)

## Release information

- File: `NightreignAffinityFix.dll`
- Architecture: x86-64
- SHA-256:
  `2ab2a6ab117c9acf1aa451081c87e3dc48244efe077ba48b364c1e2c6baf59bb`
- No graphics API imports
- No on-disk game executable patching

This is an independent community modification and is not affiliated with or
endorsed by FromSoftware, Bandai Namco, Intel, or Microsoft.
