# Officially Verified

Settings where I looked for a published source first. Each folder says what I found, along with my results and an undo file.

| Tweak | My result | Is the setting known? | I suggested then | Video |
|---|---|---|---|---|
| [GPU preemption off](GPU%20Preemption) | Worse in Valorant | Microsoft docs, for debugging | Compared both | [watch](https://youtu.be/pktHOHGgdtQ) |
| [SerializeTimerExpiration](Serialize%20Timer%20Expiration) | In the video | Windows Internals book | Recommended 1 | [watch](https://youtu.be/wil-09_5H0M) |
| [Resource sets](Resource%20Sets) | In the video | Windows keys, not documented | Suggested | [watch](https://youtu.be/U1xFWbJBEMk) |

**A documented setting is not automatically a faster one.** GPU preemption is on a Microsoft page about debugging, and turning it off cost FPS in one of my games.

One of the three, Resource Sets, uses keys that exist in Windows but has no Microsoft page that explains how to change them. I say so in its folder.

## Before you apply anything

1. **Create a restore point.** Press Start, type `Create a restore point`, press **Create**.
2. **One tweak at a time.** With five changes at once you cannot tell which one helped or broke something.
3. **Capture before and after.** Same scene, same length, at least 3 runs each. [How to benchmark a tweak](https://alchemytweaks.com/guides/benchmark-a-tweak).
4. **Check that it was written.** `.bat` files print `[OK]` or `[FAIL]` for every value. For `.reg` files, drop the file on `Check a reg file.bat` in this folder. It only reads.
5. **If you see no gain, undo it.** The page of each tweak names the file that takes it back.

> [!WARNING]
> Use a test machine or a second Windows installation if you can. You apply these files at your own risk.

## How to read the results

"I suggested then" is what I wrote when I published the video. Read it together with the numbers next to it.

| Result | Meaning |
|---|---|
| Worse | The averages moved clearly in the wrong direction on my PC |
| No difference, no clear difference | The gap is small enough to be normal variation |
| In the video | I have no results table outside the video, so I quote no numbers |

| Is the setting known? | Meaning |
|---|---|
| Microsoft docs | There is a Microsoft page, linked in the folder |
| Kernel name | The Windows kernel contains the name as a setting, but Microsoft does not explain it |
| No public documentation, no source found | I looked and found nothing I can link. That does not prove that Windows ignores it |

**Test PCs.** PC A: i3-4130, GTX 1050 Ti, 8 GB, Windows 10 22H2. PC B: i5-10400F, RX 5700 XT, 16 GB, Windows 10 22H2.

**Limits.** Each result comes from one PC and usually one test session. The older tests were not repeated across restarts and I did not record the order of the runs. My newer tests are stricter, for example [timer resolution](https://github.com/AlchemyTweaks/timer-resolution). Your hardware can give a different answer.

## More

- [YouTube](https://www.youtube.com/@Alchemytweaks), [Discord](https://discord.com/invite/jwZXATBjhR) and the free [guides](https://alchemytweaks.com/guides)
- [Verified-Tweaks](https://github.com/AlchemyTweaks/Verified-Tweaks) for the main collection
- Found a mistake, or got a different result? Open an issue with your hardware, Windows build and captures. Results that disagree with mine are welcome.
- If you would rather have your own PC measured, that is my work: [alchemytweaks.com/services](https://alchemytweaks.com/services)
