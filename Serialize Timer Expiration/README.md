# SerializeTimerExpiration

**Chooses whether one CPU core or all of them handle timers that run out.**

<a href="https://youtu.be/wil-09_5H0M"><img src="https://img.youtube.com/vi/wil-09_5H0M/mqdefault.jpg" width="320" alt="'Serialize Timer Expiration' - Improve CPU Performance - Perf Analysis - Kernel Tweaks #8"></a>

Video: ['Serialize Timer Expiration' - Improve CPU Performance - Perf Analysis - Kernel Tweaks #8](https://youtu.be/wil-09_5H0M)

| My result | Is the setting known? | What I suggested when I tested it |
|---|---|---|
| In the video | Windows Internals book | Recommended 1 |

## What it changes

| File | Data | Meaning |
|---|---|---|
| Default | not set | Windows decides |
| Value 1 | 1 | Timers are handled on one core |
| Value 2 | 2 | Timers are spread over the cores |

`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel`, value `SerializeTimerExpiration`.

## What I measured

The results are in the video. There is no separate table for this one, so I quote no numbers here.

## What is known about it

Described in *Windows Internals*, 7th edition, Part 2, published by Microsoft Press. The name is also in the kernel settings table of Windows 10 22H2. There is no page for it on Microsoft Learn.

## Apply, check, undo

1. Create a restore point: press Start, type `Create a restore point`, press **Create**.
2. **Apply:** `SerializeTimerExpiration (Value 1).reg`. Double-click it and accept the prompt.
3. **Check:** drop the `.reg` file on [`Check a reg file.bat`](../Check%20a%20reg%20file.bat). It reads the registry and shows `[OK]` or `[FAIL]` for every value.
4. Restart Windows, then capture the same scene you captured before.
5. **Undo:** `SerializeTimerExpiration (Default).reg`. Double-click it, then restart.

## Risk

Restart needed.

---

[Back to the list](../readme.MD)
