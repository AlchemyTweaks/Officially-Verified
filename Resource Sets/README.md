# Resource sets

**Gives every kind of app the same resource rules as the app in front.**

<a href="https://youtu.be/U1xFWbJBEMk"><img src="https://img.youtube.com/vi/U1xFWbJBEMk/mqdefault.jpg" width="320" alt="Resource Sets Tweaks Gave FPS Boost - Perf Analysis"></a>

Video: [Resource Sets Tweaks Gave FPS Boost - Perf Analysis](https://youtu.be/U1xFWbJBEMk)

| My result | Is the setting known? | What I suggested when I tested it |
|---|---|---|
| In the video | Windows keys, not documented | Suggested |

## What it changes

600 values: the same six in each of 100 keys under `HKLM\SYSTEM\ResourcePolicyStore\ResourceSets\PolicySets`.

| Value | Data |
|---|---|
| `CPU` | `UnmanagedAboveNormal` |
| `ExternalResources` | `ResourceIntensive` |
| `Flags` | `Foreground` |
| `Importance` | `Critical` |
| `IO`, `Memory` | `NoCap` |

## What I measured

The results are in the video. There is no separate table for this one, so I quote no numbers here.

## What is known about it

The keys and policy names exist in Windows. I found no Microsoft page that documents changing them, so this one is not official in the strict sense.

## Apply, check, undo

1. Create a restore point: press Start, type `Create a restore point`, press **Create**.
2. **Apply:** `Apply Resource Sets.reg`. Double-click it and accept the prompt.
3. **Check:** drop the `.reg` file on [`Check a reg file.bat`](../Check%20a%20reg%20file.bat). It reads the registry and shows `[OK]` or `[FAIL]` for every value.
4. Restart Windows, then capture the same scene you captured before.
5. **Undo:** `Undo Resource Sets.reg`. Double-click it, then restart.

## Risk

When everything is critical, nothing is. Background apps can take time from your game.

The undo file writes the values from my PC. **Export your own key first:**

```
reg export "HKLM\SYSTEM\ResourcePolicyStore" "%USERPROFILE%\Desktop\ResourcePolicyStore.reg"
```

Restart needed.

## Credits

Found by Kizzimo.

---

[Back to the list](../README.md)
