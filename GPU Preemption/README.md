# GPU preemption off

**A documented setting that Microsoft describes as a debugging option. With it off, Valorant ran slower on my PC.**

<a href="https://youtu.be/pktHOHGgdtQ"><img src="https://img.youtube.com/vi/pktHOHGgdtQ/mqdefault.jpg" width="320" alt="Testing Preemption Enabled VS Disabled Verified by Vendor #2"></a>

Video: [Testing Preemption Enabled VS Disabled Verified by Vendor #2](https://youtu.be/pktHOHGgdtQ)

<a href="https://youtu.be/B-3JgtuurhQ"><img src="https://img.youtube.com/vi/B-3JgtuurhQ/mqdefault.jpg" width="320" alt="Boost your FPS by disabling GPU Preemption - GPU GENERAL TWEAKS #2"></a>

Video: [Boost your FPS by disabling GPU Preemption - GPU GENERAL TWEAKS #2](https://youtu.be/B-3JgtuurhQ)

| My result | Is the setting known? | What I suggested when I tested it |
|---|---|---|
| Worse in Valorant | Microsoft docs, for debugging | Compared both |

## What it changes

`HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers\Scheduler`

| Value | Data | Default |
|---|---|---|
| `EnablePreemption` | `0` | `1`, on |

## What I measured

PC A (i3-4130, GTX 1050 Ti, 8 GB, Windows 10 22H2).

| | Preemption on | Off |
|---|---|---|
| Valorant, average FPS | 208.1 | 202.5 |
| Fortnite, average FPS | 54.1 | 53.9 |
| Valorant, `nvlddmkm.sys` DPC average (us) | 7.21 | 8.07 |
| Fortnite, `nvlddmkm.sys` DPC average (us) | 12.60 | 11.20 |

The second video is another test of the same setting. Watch both before you decide.

## What is known about it

Microsoft: [Debugging tips for WDDM drivers](https://learn.microsoft.com/windows-hardware/drivers/display/debugging-tips-for-wddm-drivers). `EnablePreemption` 0 turns it off, 1 is the default. Another page, [GPU preemption](https://learn.microsoft.com/windows-hardware/drivers/display/gpu-preemption), explains the cost: without preemption one long task can delay the desktop and trigger a graphics driver reset.

## Apply, check, undo

1. Create a restore point: press Start, type `Create a restore point`, press **Create**.
2. **Apply:** `Disable Preemption.reg`. Double-click it and accept the prompt.
3. **Check:** drop the `.reg` file on [`Check a reg file.bat`](../Check%20a%20reg%20file.bat). It reads the registry and shows `[OK]` or `[FAIL]` for every value.
4. Restart Windows, then capture the same scene you captured before.
5. **Undo:** `(Default) Enable Preemption.reg`. Double-click it, then restart.

## Risk

More risk of a graphics driver reset. Restart needed.

---

[Back to the list](../readme.MD)
