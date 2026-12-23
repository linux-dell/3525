# Linux on the Dell Inspiron 15 3525 and Vostro 3525

> Unofficial. Not affiliated with or endorsed by Dell or the Fedora Project.

## Official support

> [!NOTE]
> All official support is for Ubuntu 20.04 LTS, whose standard support ended in May 2025.

| | | | |
|---|---|---|---|
| Dell | OEM Ubuntu 20.04 image | | [Drivers & Downloads](https://www.dell.com/support/product-details/en-au/product/inspiron-15-3525-laptop/drivers) |
| Ubuntu | Certified | Inspiron 15 3525, Athlon Silver 3050U | [202111-29710](https://ubuntu.com/certified/202111-29710) |
| | | Inspiron 15 3525, Ryzen 7 5825U | [202111-29711](https://ubuntu.com/certified/202111-29711) |
| | | Vostro 3525, Ryzen 3 3250U | [202111-29707](https://ubuntu.com/certified/202111-29707) |
| | | Vostro 3525, Ryzen 5 5625U | [202111-29708](https://ubuntu.com/certified/202111-29708) |
| RHEL | Not certified | | |

Canonical notes that some regions shipped these laptops with a custom Ubuntu image, and
that standard Ubuntu images may not work well, or at all.

\*As of 2026-12-24

## Test machine

> [!NOTE]
> The test machine's Ryzen 5 5500U is not one of the certified configurations.

**Ownership**: I currently have this device

| | |
|---|---|
| Model | Inspiron 15 3525 |
| CPU | AMD Ryzen 5 5500U |
| Memory | 8 GB DDR4, 3200 MT/s (SK hynix), in one of two SO-DIMM slots |
| Storage | Micron 2400 512 GB, M.2 2230, QLC (factory), PCIe 4.0 x4 drive running at PCIe 3.0 x4. 2.5-inch drive bay with bracket and cable, empty |
| GPU | AMD Radeon (Lucienne, integrated) |
| Display | 15.6-inch LCD, 1920x1080, 120 Hz, non-touch. LG Display (factory: BOE) |
| Camera | HD (1280x720), single microphone |
| Wi-Fi | Intel Wireless-AC 9260 (factory: Realtek RTL8821CE) |
| Input | Keyboard (US International) with calculator keys, not backlit; touchpad; no fingerprint reader |
| Battery | 3-cell, 41 Wh, 84% of design capacity. ATL (factory: BYD) |
| Charger | 65 W, 4.5 mm barrel plug |
| BIOS | 1.25.0 (2025-02-11), Secure Boot enabled |
| OS | Fedora Workstation 45: the Live image (kernel 7.2.11), GNOME 51 on Wayland |

Last checked: 2026-12-24. Other configurations and versions may behave differently.

> [!NOTE]
> The tests use Fedora, but this repository prefers solutions that work on any
> distribution.

## OS installation

The Fedora 45 Workstation Live image boots normally. Installing has not been tested yet.

The BIOS setup on this laptop is the older blue-screen style and looks different from the
one in [firmware-setup](https://github.com/linux-dell/firmware-setup). Its storage mode
offers only AHCI, with no RAID On, so no change is needed there.

## Hardware status

As of Fedora 45.

| | Meaning |
|---|---|
| ✅ | Works out of the box |
| ✳️ | Works, but worth a look, for example something to optimise |
| ☑️ | Works after extra steps, such as installing a driver or running a script |
| ❗ | Works, but with a problem that affects use |
| **⚠️** | **Needs action from the user to avoid a problem** |
| 🔄 | Work in progress by us |
| ❌ | Does not work, or no solution found yet |
| ❓ | Unknown or not tested |
| ➖ | Not supported / not applicable |

| Hardware | ID | Status | Notes |
|---|---|---|---|
| AMD graphics | `1002:164c` | ✅ | `amdgpu`, hardware acceleration with `radeonsi` |
| CPU frequency scaling | | ✳️ | `acpi-cpufreq`. The BIOS leaves CPPC off and has no setting for it, so `amd_pstate` cannot load |
| Power modes | | ✅ | Power Saver, Balanced and Performance set the firmware profile to quiet, balanced and performance |
| Internal display, 120 Hz | | ✳️ | The panel supports PSR, but `amdgpu` does not turn it on |
| Automatic screen brightness | | ➖ | No ambient light sensor |
| Wi-Fi (Intel Wireless-AC 9260) | `8086:2526` | ✅ | `iwlwifi`. The factory RTL8821CE was very slow |
| Bluetooth | `8087:0025` | ✅ | `btusb` |
| Suspend (s2idle) | | ✅ | Reaches S0i3. [About 20% of the battery per day](docs/power.md#suspend) (about 0.3 W) |
| Webcam | `0c45:6d1a` | ✅ | 1280x720. Privacy light works |
| Speakers, microphone | | ✅ | Realtek ALC3254; digital microphone |
| 3.5 mm jack | | ✅ | GNOME asks which kind of device was plugged in. Tested with headphones, not with a headset microphone |
| Keyboard | | ✳️ | Volume, brightness and calculator keys work. GNOME Calculator ignores CE (sends Delete) and ± (sends F9). No backlight, no mic mute light |
| Touchpad (ELAN) | `04f3:3259` | ✅ | |
| Power LED | | ✅ | White while charging, otherwise off. Amber when the battery is low, according to Dell; not tested. Fn + H switches it to show drive activity only, no longer charging status; the key has no marking |
| Battery status and charging | | ✅ | Plugged in at 90%, it charges. Plugged in at 97% with the BIOS charge mode on Adaptive, it does not charge and shows 100% straight away. Idle on battery: about 4.1 W at 60% brightness |
| Charging limits | | ➖ | GNOME cannot set a limit. With a limit set in the BIOS setup (Battery Charge Configuration, Custom), charging stops there and GNOME shows "fully charged" with the correct percentage |
| USB-A | | ❓ | |
| USB-C | | ✅ | USB 3.2 Gen 1: 5 Gbit/s with a USB drive. Does not charge. Dell lists no display output |
| HDMI | | ❓ | |
| SD card reader (Realtek) | `0bda:0177` | ✅ | USB 2.0 reader: about 34 MB/s read with a fast card. Only appears while a card is in. Ejecting works. The card sticks out about 15 mm |
| M.2 SSD | `1344:5413` | ✅ | `nvme`, 2.4 GB/s sequential read, power saving states (APST) on |
| 2.5-inch drive bay | | ❓ | |
| Ethernet | | ➖ | No Ethernet port |
| Fingerprint reader | | ➖ | Not fitted on the test machine |

## Known issues

### Shortcuts in Dell's manual

**Problem:** Dell's manuals for both laptops list Fn + PrtScr to turn wireless on or off and
Fn + Insert to sleep. On the test machine neither does anything: with or without Fn, Insert
sends Insert, and PrtScr is on the F10 key, so Fn + PrtScr sends F10. The manual appears to
be wrong here; this is not a problem with Linux or the laptop.

**Solution:** none needed. Turn wireless off and suspend from the system menu instead.

## Guides

- [Power use](docs/power.md): suspend

## Licence

[MIT](LICENSE)
