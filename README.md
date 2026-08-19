# Nightreign Intel Hybrid CPU Stutter Fix

A targeted Windows affinity fix for an Elden Ring Nightreign stutter observed
on an Intel hybrid CPU.

Nightreign can restrict the engine worker `EWP_LOW_Single_Clus1` to logical
CPUs 1–3 (`0xE`). On the affected system, that worker suffered ready-to-run
delays as high as 60.887 ms. This DLL waits for that exact worker to be named,
queries Nightreign's current process-affinity mask, and restores only that
thread to the mask already available to the process.

It does not disable E-cores, leave CPU 0 disabled, change the process mask,
hard-code a CPU count, or patch `nightreign.exe` on disk.

This is not a universal low-FPS or shader-stutter fix. It is intended for
affected hybrid-CPU systems where Nightreign stutters despite adequate
hardware, especially when an in-session process-affinity off/on cycle removes
the problem.

## Install with Mod Engine 3

1. Close Nightreign and ME3 Manager.
2. Create:

   ```text
   me3/config/profiles/nightreign-mods/NightreignAffinityFix/
   ```

3. Copy `NightreignAffinityFix.dll` into that directory.
4. Add the contents of `ME3_SNIPPET.toml` before the other native entries in
   your Nightreign `.me3` profile.
5. Keep the profile offline with `start_online = false`.
6. Launch through ME3.

Do not co-load the separate diagnostic `NightreignAffinityTrace.dll`. Remove
any Process Lasso affinity rule for Nightreign while testing this fix.

Use only with an offline/modded launch. It has not been tested with the
official anti-cheat path.

## Verify

The DLL writes `NightreignAffinityFix-<pid>.jsonl` beside itself. Search for:

```text
"api":"targeted_fix"
```

A successful record has `description` set to `EWP_LOW_Single_Clus1`, an
applied mask equal to the queried process mask, and `result1` equal to `0x1`.

## Build from source

The v1 binary was built with Zig 0.16.0:

```powershell
zig cc -target x86_64-windows-gnu -O2 -g0 -Wall -Wextra -Werror -DUNICODE -D_UNICODE -I src -shared src/affinity_fix.c -o NightreignAffinityFix.dll -lkernel32
```

Published v1 DLL SHA-256:

```text
2ab2a6ab117c9acf1aa451081c87e3dc48244efe077ba48b364c1e2c6baf59bb
```

## Tested configuration

- Nightreign 1.3.3.0
- Intel Core Ultra 9 285H
- Mod Engine 3 early native loading
- Windows x86-64

Other hybrid Intel CPUs may exhibit the same engine-affinity problem, but they
have not all been tested.

For the full investigation, see `BLOG_POST.md`. For upload-ready mod-page copy,
see `MOD_DESCRIPTION.md`.

Licensed under Apache-2.0. This independent community modification is not
affiliated with or endorsed by FromSoftware, Bandai Namco, Intel, or Microsoft.
