# Power use

## Battery and charging

Idle on battery, with the screen on at 60% brightness: about **4.1 W**.

With the BIOS setting Battery Charge Configuration on Adaptive, as it was when the test machine arrived:

- Plugged in at 90%, it charges, at about 16 W.
- Plugged in at 97%, it does not charge. The battery reports itself as full, so GNOME
  shows 100% straight away. After unplugging, it stays at 100% for under a minute, then
  drops to the real level.

Adaptive lets the firmware choose when to stop charging, which probably explains this.
With Custom (see below), the real percentage is shown at all times.

## Charging limits

GNOME cannot set a limit: the kernel offers no charge control for this battery, so
GNOME has no Battery Charging setting.

The BIOS setup can. Under Advance, set Battery Charge Configuration to Custom, then
choose Start Charging and Stop Charging (%). Tested with 50 and 90:

- From 82%, it charged and stopped at 90%.
- Plugged in again at 90% and at 86%, it did not charge.

At the limit, the kernel reports the battery as not charging, and GNOME shows "fully
charged" with the correct percentage. Whether charging starts again below the start level
has not been tested.

## Power LED

The LED at the front shows charging: white while charging, otherwise off, also when
charging is complete. According to Dell it turns amber when the battery is low; not
tested.

Fn + H switches the LED to show drive activity instead, with no charging status at all.
Press it again to switch back. The key has no marking for this.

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
