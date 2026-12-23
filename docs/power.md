# Power use

## Suspend

The only suspend mode available is `s2idle`. It reaches S0i3, the deepest idle state on
this platform. Measured from the Fedora 45 Live image, with the lid closed on battery:

| | |
|---|---|
| Time asleep | 2 hours 8 minutes |
| Battery used | 0.6 Wh of 34.5 Wh (about 1.8%) |
| Average power | **about 0.3 W** |
| Battery loss per day | **about 20%** |
| Full battery lasts | about 5 days |
| Time in S0i3 | nearly all |

The battery reports charge, not energy, so the Wh figures use its rated 11.25 V, as UPower
does. This figure comes from a single, short test, so it is only a rough guide.

To check whether the last suspend reached S0i3:

```
sudo cat /sys/kernel/debug/amd_pmc/smu_fw_info
```

The important lines, from this machine:

```
Last S0i3 Status: Success
Time (in us) to S0i3: 31365
Time (in us) in S0i3: 7705925872
Time (in us) to resume from S0i3: 352679
```

In the same file, the active time of the display, graphics, video, audio and USB blocks
during suspend was 0, and the CPU was active for under 1 ms.
