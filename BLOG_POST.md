# How I Fixed Elden Ring Nightreign’s Stutter on an Intel Hybrid CPU

> The problem was not my frame cap, GPU settings, display mode, or an
> underpowered PC. Nightreign was pinning one important worker thread to three
> logical CPUs—and on my Intel hybrid processor, that small CPU set was a
> terrible place to put it.

## The short version

Elden Ring Nightreign had intermittent, settings-independent stutters on my
Intel Core Ultra 9 285H system. They were especially noticeable during effects
and asset-heavy moments: using an Ash of War, breaking boxes, and moving quickly
through the world.

After a series of A/B tests, an ETW trace, and a purpose-built API observer, I
found the exact cause on my machine:

- Nightreign called `SetThreadAffinityMask` itself.
- It restricted a worker named `EWP_LOW_Single_Clus1` to mask `0xE`.
- `0xE` means the thread could run only on logical CPUs 1, 2, and 3.
- That worker experienced ready-to-run delays as high as **60.887 ms**.
- Resetting its affinity to the full process mask reduced the observed maximum
  ready delay to **1.751 ms** in the smooth comparison window.

The fix is a small native DLL that waits for Nightreign to name that exact
worker, queries the process’s current affinity mask, and restores only that
thread to it. It does not disable E-cores, hard-code a CPU layout, alter the
whole process, or patch the game executable on disk.

This is best described as a targeted fix for **affected Intel hybrid-CPU
systems**, not a universal cure for every kind of Nightreign stutter.

## Why this was so confusing

The machine should not have struggled with Nightreign. Other demanding games
ran smoothly or behaved as expected when CPU-bound. Nightreign’s stutter also
survived the usual fixes:

- lowering the FPS limit;
- returning to the stock 60 FPS cap;
- NVIDIA Low Latency Ultra;
- fullscreen versus borderless;
- physically removing the FPS/FOV DLL; and
- running a much smaller Seamless-only mod profile.

That made a simple GPU-performance explanation increasingly unlikely. The
stutters were also tied to moments when the engine needed to process effects,
destruction, or rapid traversal, which suggested that one part of the engine
was occasionally failing to get CPU time when it needed it.

## The accidental fix that opened the case

The first breakthrough came from toggling CPU 0 in Task Manager while the game
was already running. Clearing CPU 0 and then restoring it made the stutter
disappear for the rest of that session.

The important detail was not “disable CPU 0.” The working sequence ended with
all logical CPUs enabled again:

```text
0xFFFE -> 0xFFFF
```

On this 16-logical-CPU system, `0xFFFE` temporarily excludes CPU 0 and
`0xFFFF` restores the full mask.

A Process Lasso rule applied at launch did **not** solve the problem. That was
the clue: Nightreign had to be changing something after Process Lasso applied
its startup rule.

## What the ETW trace showed

I captured the bad state and the successful in-session toggle with Windows
Performance Recorder, then compared stable windows before and after the
change.

One thread stood out: `EWP_LOW_Single_Clus1`.

| Measurement | Before the toggle | After the toggle |
|---|---:|---:|
| Logical CPUs observed | 1–3 only | 0–13 during the sample |
| Ready delays ≥ 5 ms | 26 | 0 |
| Ready delays ≥ 16.667 ms | 15 | 0 |
| Maximum ready delay | 60.887 ms | 1.751 ms |
| 99th-percentile ready delay | — | 0.419 ms |

The main game thread was not similarly starved. Disk utilization, hard faults,
and long DPC/ISR activity did not line up with the bad interval either. The
problem was concentrated in this worker scheduling domain.

Windows documents a thread affinity mask as a bit vector describing the
logical processors on which a thread is allowed to run. Restricting that mask
can reduce the processor time available to the thread. `SetThreadAffinityMask`
also returns the thread’s previous mask, which became useful when validating
the correction. See Microsoft’s
[`SetThreadAffinityMask` documentation](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadaffinitymask).

## Proving who set the bad mask

ETW showed the scheduler outcome, but I still wanted to know who requested it.
Was this Windows, a driver, a mod, or Nightreign itself?

I built an observe-only DLL that intercepted the relevant Windows APIs inside
`nightreign.exe` while forwarding every call unchanged. It logged the target
thread, requested mask, previous mask, return address, thread description, and
CPU-set topology through a bounded asynchronous writer.

The startup trace closed the case:

1. Nightreign read a full process mask of `0xFFFF`.
2. It performed several early process-affinity probes/cycles.
3. It queried the heterogeneous CPU topology.
4. At about 2.7 seconds into the observed startup sequence,
   `nightreign.exe+0x21E5134` called `SetThreadAffinityMask` with `0xE`.
5. The call succeeded and returned the previous mask `0xFFFF`.
6. Roughly two milliseconds later, that same thread named itself
   `EWP_LOW_Single_Clus1`.

That was a hard engine request, not an ordinary scheduler preference.

The CPU topology made the choice especially poor on this machine. Of CPUs
1–3, only CPU 1 was in the faster efficiency class and unparked at the moment
of the topology query. CPUs 2 and 3 were in the lower class and marked parked.
The mask also excluded the other faster logical CPUs while several engine
worker domains competed around the first four CPU indices.

Microsoft’s
[`SYSTEM_CPU_SET_INFORMATION` documentation](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-system_cpu_set_information)
defines the topology fields used here, including `EfficiencyClass` and the
`Parked` flag. A higher numeric efficiency class indicates a faster, less
energy-efficient processor on heterogeneous systems.

## Why Process Lasso at launch could not fix it

The ordering explains the failed startup rule.

Process Lasso can configure the process when it appears, but Nightreign creates
and configures this worker later. The game’s subsequent per-thread `0xE` write
wins.

The manual process-mask cycle worked only because it happened after the worker
already existed. A separate Windows test confirmed that, on this machine,
cycling the process mask after a test worker had been restricted reset that
worker’s effective mask to the full process mask.

That broad process cycle was useful as a diagnostic, but it was not the fix I
wanted to ship. It touches the affinity state of every existing thread.

## The targeted fix

The durable fix uses the event that occurs immediately after the bad write:
the thread receiving its exact name.

In simplified form:

```text
forward SetThreadDescription exactly as requested

if the call succeeded
and the name is exactly "EWP_LOW_Single_Clus1":
    process_mask = GetProcessAffinityMask(current_process)
    SetThreadAffinityMask(target_thread, process_mask)

restore the original result and caller-visible last error
```

The implementation deliberately does **not**:

- cycle or change the process affinity;
- permanently exclude CPU 0;
- disable E-cores in firmware or Windows;
- hard-code `0xFFFF`;
- modify any other named or unnamed thread; or
- patch `nightreign.exe` on disk.

It queries the current process mask at runtime, so it respects whatever CPUs
the process is legitimately allowed to use. Microsoft documents the process
mask as the logical processors available to the process’s threads in
[`SetProcessAffinityMask`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setprocessaffinitymask).

## How I tested it

Before trying it in Nightreign, I built a non-game integration suite around the
same Windows APIs.

The tests proved that:

- every intercepted API still forwards its original arguments and result;
- only the exact target name triggers a correction;
- a near-match does nothing;
- a failed thread-description call does nothing;
- a failed process-mask query does not attempt an affinity change;
- the original result and last-error state are preserved;
- a deliberately broken build that reapplies `0xE` is rejected;
- a test target moves from `0xE` to the full process mask;
- a non-target control remains at `0xE`; and
- the process mask itself remains unchanged.

The production DLL is x64, imports no graphics API, and records the correction
to a small JSONL log.

In the first live test, the log showed exactly one correction:

```text
thread:        EWP_LOW_Single_Clus1
previous mask: 0xE
process mask:  0xFFFF
applied mask:  0xFFFF
result:        success
failed fixes:  0
logger drops:  0
```

Subjectively, the result was immediate: the game ran smoothly through the
actions that had repeatedly triggered the problem before.

## Who should try this—and who should not

This fix is aimed at people who have all of the following:

- a Windows PC with an Intel hybrid CPU or another heterogeneous CPU layout;
- settings-independent Nightreign stalls despite otherwise adequate hardware;
- stutters during effects, destruction, or traversal; and preferably
- evidence that an in-session process-affinity off/on cycle removes the
  problem.

It may not help if your stutter is caused by shader compilation, a graphics
driver, thermal throttling, storage, insufficient hardware, another mod, or a
different engine issue. It also changes this one worker’s affinity on any
machine where it is loaded, so I do not recommend installing it merely as a
generic “performance tweak.”

The fix was developed and tested against Nightreign 1.3.3.0 on a Core Ultra 9
285H. The name-based trigger should be less fragile than patching a fixed
executable address, but future game updates can still change the worker model
or API path.

Finally, this is an injected native DLL. I use it only with an offline/modded
launch and do not recommend loading it through the official anti-cheat path.

## Closing thought

The surprising part was not that affinity could hurt performance. It was that
the obvious fixes all acted at the wrong level or at the wrong time.

The process had access to every logical CPU. Most of the game scheduled
normally. One worker was restricted later, by the game itself, to a tiny and
unfortunate heterogeneous subset. A startup affinity rule was too early; a
process-wide toggle was unnecessarily broad. The clean solution was to wait
for the exact worker to identify itself and correct only that thread.

Sometimes a “GPU-looking” frame-time spike really is one worker waiting 60 ms
for three bits in a CPU mask.
