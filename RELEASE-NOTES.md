# Release notes - Emu68 driver stack 3.0.0

Changes since 2.4.2.

## Before you upgrade

- **You need Emu68 1.1.0-beta.1 or newer.** Every driver uses `gic400.library`, which Emu68
  carries itself since that version, so this release no longer installs one. On an older Emu68
  the Installer says so and stops, and your present drivers keep working. The custom build with
  the dcache extensions is new enough.
- **The Installer offers to delete `LIBS:gic400.library`** from an earlier release. Emu68 never
  opens that file when it has its own. Keep it if the same disk also starts with an older Emu68.
- **`bcmpcie.library` is now `pcie.library`** (3.0), **and each kind of Pi has a module of its
  own beside it** in `LIBS:`: `bcm2711-pcie.hostbridge` for the Pi 4, Pi 400 and CM4,
  `bcm2712-pcie.hostbridge` for the Pi 5. The Installer puts them in place. A `bcmpcie.library`
  stays as a forwarder, so drivers built for the old name keep working.
- **Install the whole release, not single files.** `nvme.device` 1.11, `xhci.device` 6.9 and
  `xhci-legacy.device` 5.11 need `pcie.library`; with an old `bcmpcie.library` alone they do not
  start.
- **No 2.x `bcmpcie.library` may stay on the system.** It sets the PCIe port up a second time as
  soon as an old program opens it (an old `lspci` is enough), and USB and NVMe then stop until
  the next reset; a system booted from NVMe loses its system disk. The Installer replaces the one
  in `LIBS:`; look for copies elsewhere.
- **A custom Kickstart needs `pcie.library` and the Pi's module** (`bcm2711-pcie.hostbridge` on
  a CM4 or Pi 4) in place of `bcmpcie.library`. Install this release on the disk before you boot
  such a Kickstart for the first time: with no `bcmpcie.library` in the ROM, AmigaOS loads a 2.x
  one left in `LIBS:`, with the effect above.

## Raspberry Pi 5

- **The USB ports work** (`xhci.device` 6.9, with Neptune), at USB 3.0 speed in the blue ones,
  with an Emu68 for the Pi 5 that hands them over to AmigaOS. Add **both unit 0 and unit 1** of
  `xhci.device` in Neptune USB: each has one USB 3.0 and one USB 2.0 port.
- **The external PCIe connector works** (`pcie.library` 3.0), with an Emu68 for the Pi 5 that
  hands the port over to AmigaOS. An NVMe drive on it is found after every power-on, and the
  bootloader's boot order does not have to name NVMe. With nothing connected `lspci` shows the
  port alone.

## Storage

- **A drive whose interrupt cannot be attached still works** (`nvme.device` 1.11); the driver
  used to give up on it. It is then much slower.
- **A partition whose RDB entry has no usable geometry is no longer mounted** (`nvme.device`
  1.11). Only a damaged or hand-made RDB has one, and such a partition could start over the RDB
  itself. If a partition is missing, check it in HDToolBox.

## USB

- **Pulling a keyboard or mouse out of a USB hub no longer stops every other USB device**
  (`xhci.device` 6.9, `xhci-legacy.device` 5.11). It happened now and then when the device was
  in use, and lasted until the Amiga was restarted. The other devices may now pause for a second
  or so.
- **USB goes on sooner after a command times out** (`xhci.device` 6.9, `xhci-legacy.device`
  5.11): it could stand still for another 5 seconds. With `xhci-legacy.device`, a device that did
  not answer when it was plugged in could also make the next attempts fail.
- **Keyboards, mice, serial adapters and other slow devices on a hub recover better from an
  error** (`xhci-legacy.device` 5.11).

## VideoCore

- **Ready for Ctrl-Amiga-Amiga on a USB keyboard** (`vchiq.device` 0.9) with Neptune 6.6, whose
  keyboard class runs every reset handler. That reset restarts only the 68k, and `vchiq.device`
  now closes the link to the VideoCore before it, so the next start resumes the link instead of
  repairing it.

## Commands

- **The network and the other commands work with Emu68's FPU turned off** (`no_fpu`, issue #33).
  Since 2.3.0, `AddNetInterface` and all other programs in `C:` stopped there with a recoverable
  alert 0006 8881, so the network did not start.

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **3.0.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v3.0.0/RELEASE-NOTES.md) |
| `pcie.library`, with `bcm2711-pcie.hostbridge` and `bcm2712-pcie.hostbridge` | **3.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v3.0/RELEASE-NOTES.md) |
| `bcmpcie.library` (forwarder) | **3.0** | bundled with `pcie.library` |
| `openpci.library` (forwarder) | **45.14** | bundled with `pcie.library` |
| `xhci.device` (6.x) | **6.9** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.9/RELEASE-NOTES.md) |
| `xhci-legacy.device` (5.x) | **5.11** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.11/RELEASE-NOTES.md) |
| `genet.device` (netdev and SANA-II) | **5.2** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v5.2/RELEASE-NOTES.md) |
| `nvme.device` | **1.11** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.11/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | 1.9, ships `bsdsocket.library` 4.109 | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.9/RELEASE-NOTES.md) |
| VideoCore: `vchiq.device`, `videocore.audio` | **0.9** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-vchiq-driver/blob/v0.9/RELEASE-NOTES.md) |

New versions are in bold.

---

# Release notes — Emu68 driver stack 2.4.2

Changes since 2.4.1.

**If you have an NVMe drive, install this release:** it fixes two faults in `nvme.device`
that can damage files.

## Storage

- **Large reads and writes no longer damage their last few kilobytes** (`nvme.device` 1.10).
  On a drive that takes 2 MiB or more in one command, up to the last 4 KiB of some transfers
  were read or written wrong. It happened on partitions with MaxTransfer above about 2 MiB:
  those set to the `0x00FFFFFF` our README recommends, and every FAT, exFAT and NTFS partition
  the driver mounts by itself. All earlier versions have the fault, so large files written to
  such a partition may be damaged: check the ones that matter, or copy them again from the
  original. Contributed by mariuszk911.
- **Drives that keep their mapping tables in Amiga memory** (Host Memory Buffer) can no longer
  have them overwritten by stale data from the CPU cache, which could corrupt data.
  Contributed by mariuszk911. Such a drive also gets that memory back after the driver
  recovers it from an error; it used to run slower until the next start.
- **Drives that take 16 MiB or more in one command** no longer fail large transfers with a read
  or write error.

## USB

- **A device plugged in after a safe eject is noticed again** on the CM4's USB port and the
  Pi 4's USB-C port (`xhci.device` 6.8, `xhci-legacy.device` 5.10). After an eject, nothing
  plugged in there was found until a restart; with `xhci.device`, the same happened after a
  device that failed to start.
- **A USB drive that Neptune USB resets to recover it comes back** (`xhci.device` 6.8). It used
  to stay unusable until it was unplugged or the Amiga restarted.
- **A suspended USB device can wake itself** on those same two ports, also behind a hub
  (`xhci-legacy.device` 5.10): a key press brings a suspended keyboard back. Before, it stayed
  asleep and did not type.
- **USB audio playback takes a little less CPU** (`xhci.device` 6.8): about 1 % less of a CM4's
  at 44.1 kHz.

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **2.8.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v2.8.0/RELEASE-NOTES.md) |
| `gic400.library` | 1.11 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.11/RELEASE-NOTES.md) |
| `bcmpcie.library` | 2.8 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.8/RELEASE-NOTES.md) |
| `openpci.library` | 45.13 | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.8** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.8/RELEASE-NOTES.md) |
| `xhci-legacy.device` (5.x) | **5.10** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.10/RELEASE-NOTES.md) |
| `genet.device` (netdev and SANA-II) | 5.1 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v5.1/RELEASE-NOTES.md) |
| `nvme.device` | **1.10** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.10/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | 1.9 — ships `bsdsocket.library` 4.109 | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.9/RELEASE-NOTES.md) |
| VideoCore: `vchiq.device`, `videocore.audio` | 0.8 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-vchiq-driver/blob/v0.8/RELEASE-NOTES.md) |

New versions are in bold.

---

# Release notes — Emu68 driver stack 2.4.1

Changes since 2.4.0.

## USB

- **The Pi 4's USB-A ports no longer stay dead after some starts** (`xhci.device` 6.7,
  `xhci-legacy.device` 5.9). When the event ring segment table (ERST) crossed a 4 KB page
  boundary, the VL805 could not read it and reported nothing at all: no device on those
  ports worked, and Neptune USB and `USBList` hung. Whether it crossed depended on where the
  table landed in memory, so it came and went between starts, 2.3.0 and 2.4.0 alike.
- **A USB controller that stops answering no longer hangs the USB stack**
  (`xhci.device` 6.7): the driver gives up on a command after 2 seconds.

## For developers

- **PCIe errors left from an earlier start are cleared when `bcmpcie.library` starts**
  (2.8), so the next error is recorded too. The `-serial` archives print the old errors on the
  serial port first, with the packet that failed.

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | 2.7.0 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v2.7.0/RELEASE-NOTES.md) |
| `gic400.library` | 1.11 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.11/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.8** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.8/RELEASE-NOTES.md) |
| `openpci.library` | 45.13 | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.7** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.7/RELEASE-NOTES.md) |
| `xhci-legacy.device` (5.x) | **5.9** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.9/RELEASE-NOTES.md) |
| `genet.device` (netdev and SANA-II) | 5.1 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v5.1/RELEASE-NOTES.md) |
| `nvme.device` | 1.9 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.9/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | 1.9 — ships `bsdsocket.library` 4.109 | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.9/RELEASE-NOTES.md) |
| VideoCore: `vchiq.device`, `videocore.audio` | 0.8 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-vchiq-driver/blob/v0.8/RELEASE-NOTES.md) |

New versions are in bold.

---

# Release notes — Emu68 driver stack 2.4.0

Changes since 2.3.0.

## The video libraries moved to Kinora

- **`videocodec.library` and everything on it come with Kinora now**, the film
  player, from its own archive and Installer: `videocore.codec`, `rpivid.codec`
  (H.265 on the HEVC block of a Pi 4 or CM4, new), `vcjpeg.datatype`, `VCGrab` and
  `VCInfo`. Kinora's Installer also installs them without the player, for other
  programs: <https://github.com/rondoval/kinora>.
- **This archive keeps the link they need**, `vchiq.device`, with `videocore.audio`
  on it. The installer offers `vchiq.device` as a part of its own, unticked, with
  `VCHIQInfo`.
- **`VCInfo` is `VCHIQInfo` here**, and checks the link only: Emu68, the `cma`
  overlay, `vchiq.device`, the firmware and its temperature, throttling and
  `gpu_mem`. Kinora's `VCInfo` checks the video libraries.
- **Nothing installed is removed.** Video libraries installed from 2.3 keep working
  until Kinora's Installer replaces them, the old `C:VCInfo` with them.
- **Removing `vchiq.device` from memory no longer crashes** when a program opens it,
  or the Amiga reboots, at the same moment (0.8).

## Networking

- **One Ethernet driver for every TCP/IP stack.** `genet.device` 5.1 replaces
  both the netdev 4.x driver and the SANA-II 3.x one: the bundled stack uses its
  fast netdev interface, Roadshow, AmiTCP and Miami its SANA-II one, at the speed
  each had before. The installer no longer asks which driver, only whether, and
  `genet-stats` and `netdev-stats` install with it and work beside either stack.
- **SANA-II stacks get what only the netdev driver had:** the link settings in
  `ENV:genet.prefs`, interrupt tuning through `netdev-stats`, and they come up
  without a cable plugged in.
- **The bundled stack picks the fast interface by itself** (lwip-amiga 1.9,
  `bsdsocket.library` 4.109).
- **Two programs opening the Ethernet device at the same moment** no longer set it
  up twice or crash it later (`genet.device` 5.1).

## USB

- **USB audio at high rates plays cleanly, and isochronous streams cost far less
  CPU** (`xhci.device` 6.6). Completions come in batches every 1 to 8 ms instead of an
  interrupt a packet, so 192 kHz playback on a CM4 takes about 8 % of the CPU instead
  of about 40 %. Playback at 176.4 and 192 kHz no longer drops out.
- **Ctrl-Amiga-Amiga no longer loses what a filesystem on a USB drive was still
  writing** (`xhci.device` 6.6, `xhci-legacy.device` 5.8): the USB controller keeps
  running until filesystems such as PFS3 have written their pending data.
- **Taking a USB controller offline no longer corrupts memory, and one on PCIe can be
  added back without a reboot; the Pi's own USB port no longer answers up to 0.1 s
  late** (`xhci.device` 6.6, `xhci-legacy.device` 5.8).

## Storage

- **Emu68 virtual drives on NVMe** (`nvme.device` 1.9). A partition of type `0x76`
  (MBR) or Emu68's GPT type that holds a whole RDB disk, as on Emu68's SD card, shows
  up as a unit of `nvmevd.device`: its partitions mount and boot from there, and
  HDToolBox can edit it. See "Virtual drives" in its README.
- **Ctrl-Amiga-Amiga resets at once again, and no longer loses what a filesystem on
  an NVMe drive was still writing.** The drive was shut down before PFS3 and the like
  had written their pending data; now it waits for them.
- **HDToolBox from AmigaOS 3.9 can install and partition an NVMe drive** (issue #25):
  SCSI commands now report their data, status and errors as SCSI tools expect, and
  drives and virtual drives report a disk geometry, worked out from their size.
- **Fixes:** drives with a short command queue, such as the Kioxia BG4, work;
  namespaces with 4 KiB sectors report their real size to partitioning
  tools; opening `nvme.device` with flag bit 0 set no longer makes the unit refuse
  every request; a SCSI READ with `scsi_Flags` left at 0 no longer writes; filesystems
  stored in a drive's RDB load in cases that failed before; a damaged RDB is no
  longer used; the drive's clock is set from the real time, also with `nvme.device`
  in a custom Kickstart image, where it was set to 1978; `nvmeadm get-feature`, or
  any program sending an admin command without a buffer, no longer has the drive
  write to memory address 0, and `get-feature` no longer reports failures that are
  not there.

## Interrupts

- **A memory flush no longer switches every driver's interrupts off**
  (`gic400.library` 1.11). With no driver using the library, or with a second copy
  of it in memory, `Avail FLUSH` removed it: NVMe crawled, Ethernet stopped and
  Ctrl-Amiga-Amiga took 10 seconds. Emu68 runs its own copy from its ROM, so the fix
  arrives with an Emu68 that carries 1.11. Don't put the library in a custom
  Kickstart image.

## For developers

- **The video libraries' headers and examples left `Developer/`** with the libraries:
  `videocodec.h` and its backend interface, `VCPlay` and `VCShow` come with Kinora.
  `devices/vchiq.h` stays.
- **emu68-common 2.7.0:** `bitops.h`, atomic bit operations for a word several tasks
  change (`set_bit()`, `test_and_clear_bit()` and the rest, one `bset`/`bclr` each);
  `reset_guard_remove()` refuses while a reset is under way, so a driver is not
  expunged under a `C:Reboot` that is still quiescing it.
- **emu68-common 2.6.0:** `byteorder.h` works on either byte order, with `be16`/
  `be32`/`be64` and the `__be` types; the device-tree helpers read their cells with
  `be32()`. `reset_guard_set_defer()` and `reset_guard_done()` let a driver that
  filesystems sit on finish Ctrl-Amiga-Amiga from its own task, after they have
  written their data.

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **2.7.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v2.7.0/RELEASE-NOTES.md) |
| `gic400.library` | **1.11** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.11/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.7** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.7/RELEASE-NOTES.md) |
| `openpci.library` | 45.13 | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.6** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.6/RELEASE-NOTES.md) |
| `xhci-legacy.device` (5.x) | **5.8** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.8/RELEASE-NOTES.md) |
| `genet.device` (netdev and SANA-II) | **5.1** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v5.1/RELEASE-NOTES.md) |
| `nvme.device` | **1.9** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.9/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | **1.9** — ships `bsdsocket.library` **4.109** | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.9/RELEASE-NOTES.md) |
| VideoCore: `vchiq.device`, `videocore.audio` | **0.8** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-vchiq-driver/blob/v0.8/RELEASE-NOTES.md) |

New versions are in bold.

---

# Release notes — Emu68 driver stack 2.3.0

Changes since 2.2.0. The Pi's VideoCore now works for the Amiga: hardware video,
JPEG pictures, sound and screen recording, all experimental. USB 3 reads and NVMe
writes are faster, HD webcams work, older network programs run again, and the
installer asks far less on an update.

---

## Before you upgrade

- **The 5.x USB driver for classic Poseidon 4.x is now `xhci-legacy.device`** (5.6).
  The 6.x driver for Neptune keeps `xhci.device`, so the two can be installed side
  by side - for a machine that boots either stack. Nothing changes for Neptune.
- **On Poseidon 4.x:** your current `xhci.device` (5.5 or older) is left alone and
  keeps working. To use 5.6, select `xhci-legacy.device` on Trident's Hardware page,
  save, then delete `DEVS:USBHardware/xhci.device`. The installer only replaces that
  file with the 6.x driver if you ask for it, and tells you to switch Trident then.

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **2.3.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v2.3.0/RELEASE-NOTES.md) |
| `gic400.library` | **1.10** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.10/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.6** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.6/RELEASE-NOTES.md) |
| `openpci.library` | **45.13** | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.4/RELEASE-NOTES.md) |
| `xhci-legacy.device` (5.x) | **5.6** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.6/RELEASE-NOTES.md) |
| `genet.device` (4.x, netdev) | **4.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v4.4/RELEASE-NOTES.md) |
| `genet.device` (3.x, SANA-II) | **3.17** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.17/RELEASE-NOTES.md) |
| `nvme.device` | **1.7** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.7/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | **1.8** — ships `bsdsocket.library` **4.108** | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.8/RELEASE-NOTES.md) |
| VideoCore: `vchiq.device`, `videocodec.library`, `videocore.audio`, `vcjpeg.datatype` | **0.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-vchiq-library/blob/v0.4/RELEASE-NOTES.md) |

---

## New: the VideoCore (experimental)

The installer offers three parts, unticked. All need an Emu68 newer than
1.1.0-beta.1 with the `cma` overlay (`dtoverlay=cma` in the Pi's `config.txt`), so
take the `-rangeops` archive. `VCInfo` checks the setup and says what to fix.

- **`videocodec`: hardware video and pictures.** `videocodec.library` decodes H.264
  and MJPEG video and JPEG, PNG, GIF, BMP, TGA and PPM pictures on the Pi's VideoCore,
  encodes H.264 and JPEG, and scales pictures, while the 68k stays almost idle.
- **`VCGrab`** comes with it: a commodity that records an RTG screen to an MKV file,
  and grabs stills, at about 5% of the 68k for 1080p at 30 fps.
- **`vcjpeg.datatype`: faster JPEG pictures in every program** that loads pictures
  through datatypes. It takes baseline JPEGs of about 2 megapixels and more and
  leaves the rest to your JPEG datatype. Needs AmigaOS 3.2.
- **`videocore.audio`: sound through the Pi.** An AHI driver that plays to HDMI0,
  HDMI1 or the headphone jack, in stereo or 7.1. Needs AHI.

The default `gpu_mem` plays one 1080p video or records a 1080p screen; `gpu_mem=128`
adds a second video, a video during a recording and pictures over 24 megapixels.

---

## What changed

### USB

- **USB 3 reads are faster.** Large reads into ordinary memory are no longer copied
  whole: on a Pi 4 a UAS SSD reads 277 MB/s through PFS3 (235 before), a USB 3 stick
  114 MB/s (107).
- **HD webcams work,** and a camera stream takes about a quarter of the CPU instead
  of about 70%.
- **Errors do less damage.** A passing bus error no longer fails a transfer, and a
  device that refuses one transfer loses only that one.
- **Two USB drivers can no longer run the built-in controller at once.** Unit 0 is
  reserved like the PCIe controllers: the second driver is refused.
- **Many fixes** to transfers lost or left waiting around aborts, suspends and full
  rings, to devices behind hubs, and to memory corruption when an interface switches
  its alternate setting: see `xhci.device` 6.4's notes.

### Storage

- **NVMe writes are faster from ordinary buffers,** which are no longer copied: 1 MB
  writes through PFS3 run at 311 MB/s (266 before).
- **`fat95` uses its fast direct transfers** on FAT partitions of MBR and GPT disks.
- **NTFS and exFAT partitions** get the 64 KB of stack their filesystems need.

### Networking

- **Older network programs work again.** Programs written for AmiTCP can read the
  interface address (`GetIPAddress` no longer prints "N/A"), and `NetShutdown` no
  longer hangs on daemons that wait for Ctrl-C. Contributed by Renaud Schweingruber
  (TuKo1982).
- **Programs no longer miss signals** while they wait on sockets.
- **Bad settings no longer turn into odd ones.** In `genet.prefs` a value that is not
  a number leaves the default, and in `netstack.prefs` a name too long to hold is
  refused with a warning in the log rather than cut short.

### All drivers

- A program that calls `CloseDevice()` after a failed `OpenDevice()` no longer upsets
  `xhci.device`, `genet.device` or `nvme.device`.

### Installation

- **Switching archives replaces the drivers without asking.** The standard,
  `-rangeops` and `-serial` archives of a release carry the same versions, and the
  installer used to ask before replacing each one, suggesting No. It now compares the
  files: the same file is left alone, a different build is replaced. It asks only
  before putting back an older version than the one installed.
- **The Ethernet and TCP/IP questions start at what you have installed.** With no
  `genet.device` yet, the standard archive suggests the SANA-II driver and the
  `-rangeops` archive netdev, as the ReadMe recommends.
- **Updating the bundled stack no longer asks to replace your stack.** When another
  stack is installed you can now keep it: the installer then takes the SANA-II driver
  instead of netdev, rather than cancelling.
- **USB and the network come first,** then a checklist of the other components. The
  first screen names the archive you are installing from, and on the standard archive
  says when your Emu68 would run the `-rangeops` one. A last screen lists what will be
  installed before anything is copied.
- **`openpci.library` is in the checklist, ticked,** for programs such as
  `identify.library`. When another `openpci.library` is installed, most likely a PCI
  board's, it starts unticked and the installer asks before replacing it.
- **`lspci` comes with `bcmpcie.library`** instead of having its own box, and the
  installer asks before replacing another `lspci`. `gic400.library` and
  `bcmpcie.library` have boxes only in Expert mode; the drivers bring them along
  anyway.

### For developers

- The archive's `Developer/` drawer gains `gic400.library`'s autodoc and FD file,
  contributed by flype (flype44), the `videocodec.library` and `vchiq.device` headers,
  and example sources.
- Its headers gain `libraries/pci_irq.h`: one call each to attach and detach a PCIe
  device's interrupt through `bcmpcie.library`, as the USB and NVMe drivers do. The
  interrupt types it takes come from `libraries/bcmpcie.h`, also new.
- `emu68-common` 2.1 to 2.3: see its notes.

---

## Known limitations

- One network interface at a time besides loopback.
- Non-Ethernet SANA-II drivers (PPP, SLIP, Token Ring, ArcNet) are not
  supported.
- `ping RECORDROUTE`, published/proxy `arp` entries and Roadshow's
  `SBTC_LOG_FILE_NAME` are not implemented.
- The receive mode is chosen per interface, not per connection: a machine that
  downloads and answers requests at the same time gets one setting for both.
- Two PCIe devices that share one INTx line: only the first can use INTx. MSI
  and MSI-X are not affected.
- **The VideoCore parts:** H.264 is 8-bit, up to 1920x1080, and MJPEG goes up to 4096
  wide and 1920 tall. If the VideoCore stops answering, press Ctrl-Amiga-Amiga:
  `C:Reboot` restarts only the 68k. `VCGrab` has no sound and no mouse pointer. The
  full list is in `Documentation/emu68-vchiq-library/RELEASE-NOTES.md`.

---

# Release notes — Emu68 driver stack 2.2.0

Changes since 2.1.1. Network replies come back twice as fast, the network
keeps its speed on a busy machine, and USB, NVMe and PCIe interrupts cost
less. There is a new `NetSpeed` throughput monitor, and bug fixes across the
drivers.

Read *Before you upgrade* first: the 6.3 USB driver needs Poseidon 6.2, and
some `genet.device` settings changed.

---

## Before you upgrade

- **`xhci.device` 6.3 needs Poseidon for AmigaOS 6.2.** Update Poseidon at the
  same time. With an older Poseidon 6.x, a USB device can hang after an
  endpoint stall. The 5.x driver for classic Poseidon 4.x is not affected.
- **Update `bsdsocket.library` and `genet.device` together.** The faster
  replies need both. A mixed pair works, just without that gain.
- **`genet.device` runs at task priority 15** (both the netdev and the SANA-II
  driver). If you set `UNIT_TASK_PRIORITY` in `genet.prefs` yourself, your value
  still applies; remove the line to get the new default. Values are now limited
  to 6–19.
- **Six netdev `genet.device` settings are gone:** `RX_COALESCE_USECS`,
  `RX_COALESCE_FRAMES`, `TX_COALESCE_FRAMES`, `PERIODIC_TASK_MS`,
  `LINK_POLL_MS`, `UNIT_STACK_SIZE`. Left in `genet.prefs` they are ignored, so
  nothing breaks. The stack now sets interrupt timing by itself; to fix it by
  hand, use `netdev-stats RXUSECS <n> RXFRAMES <n> TXFRAMES <n>` (takes effect
  at once, no reboot), and `RXUSECS 0 RXFRAMES 0` hands control back.

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **2.0.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v2.0.0/RELEASE-NOTES.md) |
| `gic400.library` | **1.9** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.9/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.5** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.5/RELEASE-NOTES.md) |
| `openpci.library` | **45.13** | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.3** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.3/RELEASE-NOTES.md) |
| `xhci.device` (5.x) | **5.5** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.5/RELEASE-NOTES.md) |
| `genet.device` (4.x, netdev) | **4.3** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v4.3/RELEASE-NOTES.md) |
| `genet.device` (3.x, SANA-II) | **3.16** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.16/RELEASE-NOTES.md) |
| `nvme.device` | **1.6** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.6/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | **1.6** — ships `bsdsocket.library` **4.106** | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.6/RELEASE-NOTES.md) |

---

## What changed

### Networking

- **Replies come back twice as fast.** A one-byte request and one-byte reply
  takes **501 µs** (2.1.1: 993 µs). File shares (SMB, NFS), `ssh` and running
  programs off a share all benefit. The stack tells `genet.device` when a
  program is waiting for a reply, and the driver hands over incoming packets at
  once; busy downloads are still batched and keep their speed. Nothing to
  configure.
- **Less CPU per packet** in both `genet.device` drivers, sending and receiving.
- **`NetSpeed`**, a new window showing throughput in both directions, link
  speed and a graph of the last few minutes, for any interface. Settings are in
  its menu and can be saved. Installed to `C:` with an icon; start it from
  Workbench or with `Run >NIL: C:NetSpeed`.
- **SANA-II:** faster transfers. Large UDP datagrams are sent complete or not at
  all, and with `genet.device` 3.16 a 64 KB datagram goes out at wire speed.
- **Fixed:** a crash when a connection arrived while a listening socket was
  being handed from one program to another.

### `genet.device` 3.16 (SANA-II) fixes

- `Offline` followed by `Online` no longer crashes or leaks memory, and a failed
  `Online` can be retried.
- Correct received data after a warm reboot from the netdev driver or Linux.
- A gigabit link no longer comes up unable to send after the netdev driver has
  run.
- A write that finds the transmit queue full waits instead of failing, so fast
  senders no longer lose packets. A write larger than 2028 bytes fails with
  `S2ERR_MTU_EXCEEDED` instead of corrupting memory.
- Going offline while another program is sending no longer crashes.
- A declined packet filter no longer loses the waiting read request;
  `S2EVENT_CONFIGCHANGED` is accepted.

### USB

- **Cheaper interrupts** with MSI and MSI-X, in both the 6.x and 5.x driver.
- **6.x:** Poseidon 6.2 now clears halted endpoints itself, including for
  classes that never did, and USB transfer errors are reported precisely so
  it can recover the device.
- **6.x:** one bad packet on an audio or video stream no longer stops the whole
  stream.
- **6.x:** transfers no longer get lost or time out after a class resets an
  endpoint — for example a mass-storage reset, a printer reset, or opening some
  USB serial adapters.
- **Both:** a request for a root-hub port that does not exist no longer crashes.

### NVMe

- Less work per command and faster data copies.
- MSI-X interrupts are handled as the NVMe specification requires.
- **Fixed:** with legacy INTx interrupts, some controllers (Realtek 10ec:5765)
  froze the machine on the first read or write.
- **Custom Kickstart:** `nvme.device` reports its correct size to the ROM scan,
  so `build-kickstart.sh` shows the right free space.

### PCIe and interrupts

- **`gic400.library`** handles all pending interrupts in one pass, making every
  driver's interrupts cheaper.
- **`bcmpcie.library`** masks MSI and MSI-X inside the Pi's PCIe controller,
  which is what makes the USB and NVMe interrupts cheaper.
- **Fixed:** PCIe devices now work on a CM4 with 4 GB of RAM or more. No device
  could transfer data there, so an NVMe drive never came up.
- **Fixed:** masking an INTx interrupt now works, so a removed interrupt server
  can no longer leave its device interrupting.
- **Fixed:** a possible crash at boot if memory runs out while scanning the PCIe
  bus.
- **Fixed:** a message for an MSI vector that has no server attached no longer
  raises an interrupt nobody handles.
- Interrupt servers may use register `A5`, as Exec allows.
- **For developers:** `bcmpcie.library` 2.5 and `emu68-common` 2.0.0 change some
  API behaviour; see their release notes.

### Installation

- The `Install` icon now opens `SYS:System/Installer`, where AmigaOS 3.2 keeps
  it.
- Every module is built with link-time optimization. The modules for a custom
  Kickstart take slightly less room in total.

---

## Known limitations

- One network interface at a time besides loopback.
- Non-Ethernet SANA-II drivers (PPP, SLIP, Token Ring, ArcNet) are not
  supported.
- `ping RECORDROUTE`, published/proxy `arp` entries and Roadshow's
  `SBTC_LOG_FILE_NAME` are not implemented.
- The receive mode is chosen per interface, not per connection: a machine that
  downloads and answers requests at the same time gets one setting for both.
- Two PCIe devices that share one INTx line: only the first can use INTx. MSI
  and MSI-X are not affected.

---

# Release notes — Emu68 driver stack 2.1.0

Changes since 2.0.0. The TCP/IP stack stops being tied to the Pi's own Ethernet
port — it now drives ordinary SANA-II network hardware as well — network
control grows the Roadshow-style commands it was missing, and every driver in
the stack can be built into a custom Kickstart ROM, so a machine can boot from
USB or NVMe.

- **Your existing network card works with the bundled stack.** A Zorro or
  PCMCIA Ethernet card, or a USB Ethernet adapter, no longer rules out
  lwip-amiga: the stack drives Ethernet-type SANA-II drivers itself now, and
  detects which kind of driver it is talking to.
- **Roadshow-style network control.** `AddNetInterface`,
  `RemoveNetInterface`, `NetShutdown`, `arp`, `ping`, `traceroute`,
  `GetNetStatus`/`ShowNetStatus`, and a `NetLogViewer` commodity that shows
  what the stack is doing. The conformance score reaches a clean 142/142.
- **Boot from USB or NVMe in a custom Kickstart ROM.** Nothing changes for a
  normal `DEVS:`/`LIBS:` install.
- **exFAT partitions mount** on NVMe — which can renumber `NVME<n>:`, see
  below.

Two things can leave a working machine behaving differently, so read *Before
you upgrade* first. Which archive to take, and what the installer asks, are in
the [README](https://github.com/rondoval/emu68-driver-stack/blob/main/README.md)
and in the `ReadMe` beside this file in the archive.

---

## Before you upgrade

**Network configuration moved out of `ENVARC:netstack.prefs`.** Interface
settings — `DEVICE`, `UNIT`, `MODE`, `ADDRESS`, `NETMASK`, `GATEWAY`, `VLAN` —
are no longer read from it. Each interface now has its own file in
`DEVS:NetInterfaces/`, added at boot by `AddNetInterface` from
`S:Network-Startup`, which the installer sets up for you. `netstack.prefs`
keeps the stack-wide keys (`HOSTNAME`, `DOMAIN`, `DNS1`/`DNS2`, `MDNS*`,
`NETWORK`) and those still work. **A fixed address configured under 2.0 must be
re-entered** in `DEVS:NetInterfaces/genet` — otherwise the machine comes up on
DHCP. The installer shows a screen when it finds a 2.0-era prefs file, and
changes nothing itself; the archive `ReadMe` lists which key moves where.

**`NVME<n>:` numbering can shift.** exFAT partitions mount now, and each takes
the next free `NVME<n>:`, so a partition that follows an exFAT one may come up
under a different number than in 2.0. RDB partitions keep the names their RDB
carries and are unaffected.

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **1.9.1** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v1.9.1/RELEASE-NOTES.md) |
| `gic400.library` | **1.8** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.8/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.4/RELEASE-NOTES.md) |
| `openpci.library` | 45.12 | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.2** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.2/RELEASE-NOTES.md) |
| `xhci.device` (5.x) | **5.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.4/RELEASE-NOTES.md) |
| `genet.device` (4.x, netdev) | **4.2** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v4.2/RELEASE-NOTES.md) |
| `genet.device` (3.x, SANA-II) | **3.15** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.15/RELEASE-NOTES.md) |
| `nvme.device` | **1.5** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.5/RELEASE-NOTES.md) |
| lwip-amiga (TCP/IP stack) | **1.5** — ships `bsdsocket.library` **4.105** | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.5/RELEASE-NOTES.md) |

---

## What changed

### Networking — the stack drives your existing hardware

lwip-amiga gains a **SANA-II backend**. Besides its native `netdev`
interface it now drives classic Ethernet-type SANA-II drivers — Poseidon USB
Ethernet adapters, Zorro and PCMCIA cards, and the SANA-II `genet.device` —
detecting which kind a device speaks when the interface is added; the new
`TYPE` option in the interface file forces `NETDEV` or `SANA2` when the probe
needs overriding. Non-Ethernet SANA-II (Token Ring, ArcNet, serial-line
drivers) is not supported. SANA-II is copy-based and offload-blind, so expect
roughly 290/300 Mb/s against it rather than the netdev numbers.

Network control is now Roadshow-shaped. `AddNetInterface` brings interfaces up
from `DEVS:NetInterfaces/` files and blocks until they are actually usable —
link up, DHCP lease bound. It reads **Roadshow's interface files unchanged**
(options that only tune Roadshow are accepted and ignored, unsupported ones 
are warned about; a fixed address needs `GATEWAY=` added, as the stack does
not read `DEVS:Internet`), finds a bare driver name in `DEVS:Networks/`,
and honours `HARDWAREADDRESS` to set the MAC address; `RemoveNetInterface`
takes one down again; and `NetShutdown` stops the whole stack, waits for
network programs to quit, and unloads the library. `arp` displays, sets and
deletes ARP entries, with the classic `SIOCSARP`/`SIOCGARP`/`SIOCDARP`
`IoctlSocket()` requests behind it.
`ping` and `traceroute` arrive with Roadshow-compatible templates, and
`setsockopt(IP_HDRINCL)` now works for raw sockets. `GetNetStatus` and
`ShowNetStatus` answer the Roadshow status query.

The stack also **logs in every build**, not just debug ones: interface
bring-up and removal, driver selection, link changes, DHCP leases, DNS and
mDNS, mistakes in `netstack.prefs`, and shutdown. The log is delivered over the
public `SBTC_LOG_HOOK` tag so any program can subscribe, application `syslog()`
output joins it, and the new `NetLogViewer` commodity (Shift-Alt-F8, or
Exchange) shows it in a window and saves it to a file. A short boot backlog is
replayed to a viewer that starts late.

TCP **out-of-band data** works end to end — `MSG_OOB`, `SO_OOBINLINE`,
`SIOCATMARK`, `WaitSelect()` exception sets and the `SetSocketSignals()` urgent
signal — which takes the bsdsocktest conformance score from 138/142 to a clean
**142/142**. `FIOASYNC` became a real per-socket SIGIO toggle, and
`SBTC_ERRNOSTRPTR`/`SBTC_HERRNOSTRPTR` return BSD error text. One fix worth
naming: UDP `connect()` now commits the local address the BSD way, so
`getsockname()` reports the real source address instead of `0.0.0.0`, and
connecting toward a destination with no route fails with `ENETUNREACH` instead
of appearing to succeed.

See the [component notes](https://github.com/rondoval/lwip-amiga/blob/v1.5/RELEASE-NOTES.md)
for the full list, including the interface-file format.

### Boot from USB or NVMe in a custom Kickstart ROM

This one spans the whole stack. `bcmpcie.library` 2.4 initialises early enough
in the Kickstart boot sequence to serve drivers before DOS exists;
`gic400.library` 1.8 works when embedded in a ROM image, which it previously
did not; both `xhci.device` lines come up during that sequence, so USB
keyboard, mouse and drives are live in the early boot menu; and `nvme.device`
1.5 moves its romtag into the coldstart window so its namespaces are probed
after Emu68's own modules exist — at its old priority it ran before
`devicetree.resource` and `gic400.library`, and NVMe never came up at all.

Together that makes a Kickstart image that can boot the machine from a USB or
NVMe drive. **Nothing changes for a normal `DEVS:`/`LIBS:` installation** —
this is only about ROM images, which are built separately.

### Storage — exFAT automount

`nvme.device` 1.5 mounts **exFAT** filesystems on MBR, GPT and superfloppy
disks through `L:exFATFileSystem` (dostype `FATX`), alongside FAT (`fat95`) and
NTFS (`NTFileSystem3G`). These are the same three recipes `massstorage.class`
uses, so a drive behaves the same whether it is in a USB enclosure or an NVMe
slot. A filesystem whose handler is not installed is skipped rather than
mounted dead. This is what can renumber `NVME<n>:` — see *Before you upgrade*.
See the [component notes](https://github.com/rondoval/emu68-nvme-driver/blob/v1.5/RELEASE-NOTES.md).

### Ethernet — the SANA-II line joins the `-rangeops` archives

`genet.device` 3.15 moves its datapath onto the stack's shared cache
operations, so a `-rangeops` build uses Emu68's fast inline cache instructions
like the rest of the stack. In 2.0 only the netdev line benefited, so a
Roadshow, AmiTCP or Miami user on a custom Emu68 now has a reason to take the
`-rangeops` archive. Those builds also check the `/emu68` device tree's
`dcache-range-ops` capability at init and refuse to load on firmware that would
Line-F trap, instead of crashing. One reliability fix: a malformed receive
descriptor could make the driver invalidate cache lines past the end of the
receive buffer, and the invalidate now happens only after the descriptor passes
its checks. See the
[component notes](https://github.com/rondoval/emu68-genet-driver/blob/v3.15/RELEASE-NOTES.md).

### Installing

The installer now asks for the Ethernet driver and the TCP/IP stack as **two
separate questions**, because the bundled stack no longer implies the netdev
driver. Picking netdev still answers both, since nothing else can open it.
Choosing the SANA-II driver leaves the stack question open — pair it with
Roadshow as before, or with the bundled stack. The bundled stack can also be
installed with no `genet.device` at all, which is the right answer when you
connect through a card or USB adapter.

It also warns when it finds a 2.0-era `ENVARC:netstack.prefs` whose interface
keys it knows are now ignored, installs the commented interface-file sample to
`SYS:Storage/NetInterfaces/` as a template for describing other hardware.
`nvmeinfo` and `nvmeadm` are now installed when missing even if you keep an
existing `nvme.device`.

## Known limitations

- **One network interface at a time.** Besides loopback the bundled stack
  carries a single interface; a second `AddNetInterface` is refused. If
  `DEVS:NetInterfaces/` holds more than one file, the boot line adds the one
  with the highest `PRI=` icon tooltype and silently skips the rest — keep the
  spares in `SYS:Storage/NetInterfaces/`. Swap interfaces with
  `RemoveNetInterface` followed by `AddNetInterface`.
- Non-Ethernet SANA-II drivers (PPP, SLIP, Token Ring, ArcNet) are not
  supported by the bundled stack.
- `ping RECORDROUTE`, published/proxy `arp` entries, and Roadshow's
  `SBTC_LOG_FILE_NAME` log file are not implemented.

## Build & tooling

A hardcoded `-m68040` was removed across the whole stack. It overrode the
toolchain's `M68K_CPU`, so a build targeting anything other than a 68040
silently produced 68040 code anyway; every component picks up the fix, which is
the only change in `emu68-common` 1.9.1 and `genet.device` 4.2.
`scripts/check-regargs.py` is gone — gcc 16.2 made the register-argument ABI
check it performed unnecessary.

---

# Release notes — Emu68 driver stack 2.0.0

> **2.0.0 is a big release — treat it as beta.** Nearly everything in the
> networking path is new: a TCP/IP stack, a new driver ABI, a rewritten Ethernet
> driver, and a second USB driver line. Keep a bootable backup of your current
> `LIBS:` and `DEVS:` before installing, and please report what breaks.

The big one: your Amiga gets a TCP/IP stack of its own, USB 3.0 works properly
on the new Poseidon, and the installer now asks which Ethernet and USB driver
you want instead of deciding for you.

- **A TCP/IP stack is included.** `bsdsocket.library` (lwip-amiga) is a modern
  networking stack that configures itself over DHCP the first time a program
  uses it — no third-party stack needed. The `netinfo`, `netdev-stats` and
  `mdns` tools come with it.
- **Ethernet got much faster.** `genet.device` was rewritten (4.x) to work with
  that stack: packets move without being copied, and the Pi's hardware does the
  checksums.
- **Real USB 3.0.** A new `xhci.device` (6.x) for Poseidon for AmigaOS 6.x
  presents USB 3.0 devices as what they are instead of disguising them as USB
  2.0, and adds the fast transfer mode that UAS mass storage uses.
- **Four archives instead of one** — see *Which archive to install* below.

Every other component moves forward too: `emu68-common` 1.9.0, `gic400.library`
1.7, `bcmpcie.library` 2.3, `nvme.device` 1.4.

---

## Before you upgrade

Three things can leave you without a working device if you answer the installer
wrongly. It asks about all of them, so read these first.

**The bundled stack drops every SANA-II interface you have.** The new
`bsdsocket.library` is not a SANA-II stack: it drives network hardware over the
new *netdev* interface, and `genet.device` 4.1 is the only driver in existence
that speaks it. A Zorro or PCMCIA Ethernet card, a USB Ethernet adapter, a PPP
or SLIP dial-up link — all of those have SANA-II drivers only, and none of them
will work once the bundled stack is installed. If you use any of them, choose
the **SANA-II** `genet.device` (3.14) instead.

**Ethernet.** The default `genet.device` (4.1) works only with the bundled
`bsdsocket.library`. Roadshow, AmiTCP and Miami cannot use it. To keep your
existing TCP/IP stack, choose the **SANA-II** `genet.device` (3.14) when the
installer asks. Choosing the bundled stack replaces your current
`bsdsocket.library` — the old one is kept as `bsdsocket.library.orig`.

**USB.** The default `xhci.device` (6.1) works only with Poseidon for AmigaOS
6.x; on classic Poseidon 4.x it does nothing at all. On 4.x, choose the **5.x**
driver when the installer asks. The 5.x driver also runs on Poseidon 6.x, only
more slowly, so picking it is safe if you are unsure. Poseidon itself is
distributed separately, so the installer cannot detect which one you have.

---

## What to download and install

**The one thing that decides everything: does your Emu68 have the dcache
extensions?**

They are not part of official Emu68 — they are a separate change to its JIT that
has not been merged upstream, so having them means running
[a custom Emu68 build](https://github.com/rondoval/Emu68/releases/tag/v1.1-alpha-with-rangeops).
Without them the drivers still work, but the cache housekeeping around every
transfer has to be done the slow way — and the bundled TCP/IP stack, which is
built around that housekeeping being cheap, ends up *slower* than the plain old
SANA-II driver. So on official Emu68 there is no point installing the netdev
Ethernet driver at all: take the standard archive and pair the SANA-II driver
with Roadshow, AmiTCP or Miami. On
[a custom build with the extensions](https://github.com/rondoval/Emu68/releases/tag/v1.1-alpha-with-rangeops),
take the `-rangeops` archive and the netdev driver with the bundled
`bsdsocket.library`, which gets you close to gigabit line rate. USB is a
separate, independent question: it depends only on which Poseidon you run.

**Find your row.**

| Your Emu68 | Your Poseidon | Download | Ethernet | USB |
|---|---|---|---|---|
| Official, 1.1 alpha.1 or newer | classic 4.x | `emu68-drivers-2.0.0.lha` | **SANA-II** 3.14 + Roadshow / AmiTCP / Miami | `xhci.device` **5.3** |
| Official, 1.1 alpha.1 or newer | for AmigaOS 6.x | `emu68-drivers-2.0.0.lha` | **SANA-II** 3.14 + Roadshow / AmiTCP / Miami | `xhci.device` **6.1** |
| Custom build with the dcache extensions | classic 4.x | `emu68-drivers-2.0.0-rangeops.lha` | **netdev** 4.1 + the bundled `bsdsocket.library` | `xhci.device` **5.3** |
| Custom build with the dcache extensions | for AmigaOS 6.x | `emu68-drivers-2.0.0-rangeops.lha` | **netdev** 4.1 + the bundled `bsdsocket.library` | `xhci.device` **6.1** |

The two `-serial` archives are the same drivers with serial-port diagnostics —
take one only when chasing a problem. Installing a `-rangeops` archive on an
Emu68 without the extensions is safe: the installer checks, says so, and stops
without changing anything.

What the extensions are worth — measured TCP throughput over gigabit Ethernet
with the bundled stack:

| Archive | Emu68 | Download | Upload |
|---|---|---|---|
| standard | official build | 104 Mb/s | 79 Mb/s |
| standard | custom build with the extensions | 698 Mb/s | 477 Mb/s |
| `-rangeops` | custom build with the extensions | near line rate | near line rate |

Why the extensions make that much difference is explained in
[DEVELOPING.md](https://github.com/rondoval/emu68-driver-stack/blob/main/DEVELOPING.md#the-dcache-extensions).

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **1.9.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v1.9.0/RELEASE-NOTES.md) |
| `gic400.library` | **1.7** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.7/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.3** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.3/RELEASE-NOTES.md) |
| `openpci.library` | 45.12 | bundled with `bcmpcie.library` |
| `xhci.device` (6.x) | **6.1** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v6.1/RELEASE-NOTES.md) |
| `xhci.device` (5.x) | **5.3** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.3/RELEASE-NOTES.md) |
| `genet.device` (4.x, bundled stack) | **4.1** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v4.1/RELEASE-NOTES.md) |
| `genet.device` (3.x, SANA-II) | **3.14** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.14/RELEASE-NOTES.md) |
| `nvme.device` | **1.4** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.4/RELEASE-NOTES.md) |
| `bsdsocket.library` (lwip-amiga) | **4.103** (lwip-amiga 1.3) | [RELEASE-NOTES.md](https://github.com/rondoval/lwip-amiga/blob/v1.3/RELEASE-NOTES.md) |

---

## What changed

### Networking — a TCP/IP stack of your own

`bsdsocket.library` joins the archive: a modern stack built on lwIP, installed
together with the 4.x Ethernet driver. It configures itself over DHCP the first
time an application opens it; a fixed address, the hostname and the driver to
use live in `ENVARC:netstack.prefs`, and `netinfo` shows what it settled on.
`mdns` looks up and announces `.local` names. Like lwIP itself, lwip-amiga is
BSD-3-Clause licensed — the rest of the stack is GPL-2.0 or MPL-2.0/GPL-2.0+.

The 4.x `genet.device` was rewritten for it. Packets are handed straight between
the stack and the Ethernet hardware with no copying in between, the Pi computes
and checks the TCP/IP checksums itself, and interrupts are batched — which is
where the speeds in the table above come from. The SANA-II driver (3.14) stays
in the archive for anyone using Roadshow, AmiTCP or Miami.

### USB — real USB 3.0 on Poseidon 6.x

The 6.x `xhci.device` line drops the translation the 5.x line has to do: a
SuperSpeed device now reaches the USB stack as a SuperSpeed device, on a real
SuperSpeed hub, because Poseidon for AmigaOS 6.x understands USB 3.0 itself. It
also supports the fast parallel transfer mode that UAS mass storage uses, so
USB 3.0 drives are noticeably quicker. The 5.x line (5.3) is unchanged apart
from being rebuilt.

### Installing

The `-rangeops` archives now ask Emu68 up front whether it supports the newer
cache instructions and stop if it does not, so you cannot end up with drivers
that refuse to start after a reboot. `gic400.library` is installed like every
other library now; previously it was skipped whenever a copy was already in
memory, which could quietly leave an old version in place. If your Emu68 carries
its own `gic400.library`, the copy in `LIBS:` is simply never used — the
installer says so on the final screen. All the installer's screens were also
reflowed to fit the Installer window, and the ReadMe gained an *After
installation* section listing what to do once you reboot.

Every other component brings its own fixes — follow the links in the table above.

---

# Release notes — Emu68 driver stack 1.2.3

Changes since 1.1.0. `nvme.device` advances to 1.2 (automount rework, SCSI and
partition reliability fixes, batched DMA cache maintenance), `bcmpcie.library`
advances to 2.1 (no longer crashes when opened on a system without
PiStorm/Emu68), and the shared `emu68-common` support library advances to
1.7.0; every other component keeps its 1.1.0 version. The stack ships as a
single `emu68-drivers-1.2.3.lha` archive with the Commodore Installer script.

---

## Breaking changes

`nvme.device` 1.2 renames automounted MBR/GPT partitions from `MS<n>:` to
`NVME<n>:`. See the [component notes](https://github.com/rondoval/emu68-nvme-driver/blob/v1.2/RELEASE-NOTES.md#breaking-changes)
for what needs updating.

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | **1.7.0** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v1.7.0/RELEASE-NOTES.md) |
| `gic400.library` | 1.5 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.5/RELEASE-NOTES.md) |
| `bcmpcie.library` | **2.1** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.1/RELEASE-NOTES.md) |
| `openpci.library` | 45.12 | bundled with `bcmpcie.library` |
| `xhci.device` | 5.2 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.2/RELEASE-NOTES.md) |
| `genet.device` | 3.11 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.11/RELEASE-NOTES.md) |
| `nvme.device` | **1.2** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.2/RELEASE-NOTES.md) |

---

## What changed

### `nvme.device` 1.2 — automount rework and reliability fixes

The driver drops its vendored A4091 mounter for the shared `rondoval/mounter`
fork, mounting FAT and NTFS partitions on MBR, GPT and superfloppy disks from a
per-filesystem recipe instead of hardcoded policy. `HD_SCSICMD` responses (INQUIRY,
MODE SENSE, REQUEST SENSE, READ CAPACITY, VPD, READ/WRITE) no longer overrun the
caller's buffer, legacy MBR/GPT partition extents are now exact instead of
CHS-rounded, and partition-table parsing past 4 GB and of malformed structures is
hardened. DMA cache maintenance moves onto `emu68-common` 1.7.0's `cache_ops.h`,
batched and emitted inline. See the
[component notes](https://github.com/rondoval/emu68-nvme-driver/blob/v1.2/RELEASE-NOTES.md) for full detail,
including the breaking automount rename above.

### `bcmpcie.library` 2.1 — crash fix for non-Emu68 systems

Opening the library on an Amiga without PiStorm/Emu68 used to crash the machine.
It now fails cleanly instead: `OpenLibrary` returns `NULL`, so software that
needs PCIe can handle its absence gracefully. See the
[component notes](https://github.com/rondoval/emu68-pcie-library/blob/v2.1/RELEASE-NOTES.md) for detail.

---

## Build & tooling

### `emu68-common` 1.7.0

The shared support library gains the `barrier.h` and `cache_ops.h` headers and a
standard `strncmp`, and goes back to targeting NDK 3.2 only. `nvme.device` 1.2 is
the first driver to consume `cache_ops.h`, for its batched, inlined DMA cache
maintenance (see above); `xhci.device` and `genet.device` are otherwise
unchanged from 1.1.0.

### Cache-op routing selectable at configure time

`cache_ops.h` emits its DMA cache range operations inline, through a private
LINE-F opcode that only a patched Emu68 decodes. The new
`EMU68_FORCE_LVO_CACHE_OPS` option (default `OFF`) routes `cache_pre_dma()` /
`cache_post_dma()` back through exec's `CachePreDMA` / `CachePostDMA` for an Emu68
that doesn't carry the opcode, and is forwarded to the components that consume
`cache_ops.h` — `xhci.device`, `genet.device` and `nvme.device`. CI builds set it
`ON`, so released binaries keep the LVO path. See
[DEVELOPING.md](https://github.com/rondoval/emu68-driver-stack/blob/main/DEVELOPING.md#the-dcache-extensions).

---


# Release notes — Emu68 driver stack 1.1.0

Changes since 1.0.6. `xhci.device` advances to 5.2; every other component is
unchanged. The stack ships as a single `emu68-drivers-1.1.0.lha` archive with the
Commodore Installer script.

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | 1.6.0 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v1.6.0/RELEASE-NOTES.md) |
| `gic400.library` | 1.5 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.5/RELEASE-NOTES.md) |
| `bcmpcie.library` | 2.0 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.0/RELEASE-NOTES.md) |
| `openpci.library` | 45.12 | bundled with `bcmpcie.library` |
| `xhci.device` | **5.2** | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.2/RELEASE-NOTES.md) |
| `genet.device` | 3.11 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.11/RELEASE-NOTES.md) |
| `nvme.device` | 1.1 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.1/RELEASE-NOTES.md) |

---

## What changed

### `xhci.device` 5.2 — USB 3.0-aware stack compatibility

`xhci.device` presents SuperSpeed devices to the USB stack as high-speed through
its USB 3.0 ↔ USB 2.0 translation layer. The device descriptor returned to the
stack now clamps `bcdUSB` to `0x0210` for devices reporting USB 3.0 or later, so
the advertised USB revision matches that high-speed presentation. This keeps a
USB 3.0-aware stack — one that reads `bcdUSB` — from seeing a SuperSpeed revision
that contradicts the device it is handed. See the
[component notes](https://github.com/rondoval/emu68-xhci-driver/blob/v5.2/RELEASE-NOTES.md) for details.


# Release notes — Emu68 driver stack 1.0.6

Changes since 1.0.5. A build-system update only — the drivers themselves are
unchanged from 1.0.5 (every component keeps its 1.0.5 version). Not tagged as a
release; superseded by 1.1.0.

---

## Build & tooling

The cross-toolchain build image moved to `ghcr.io/rondoval/amiga-build-container`,
and a single top-level `build.sh` now drives the whole edit-build-test loop —
container build, `.lha` packaging, and upload to a live Amiga over Amiga Explorer
— behind `--build` / `--package` / `--upload` / `--dry-run` (on top of
`scripts/docker-build.sh`, which CI shares).

---


# Release notes — Emu68 driver stack 1.0.5

First public release of the full driver stack for PiStorm/Emu68 on the Raspberry
Pi 4B / CM4. The stack is built and distributed as a single
`emu68-drivers-1.0.5.lha` archive with a Commodore Installer script.

This document is the top-level summary; each component ships its own detailed
release notes (linked below).

---

## Component versions in this release

| Component | Version | Detailed notes |
|---|---|---|
| `emu68-common` (support library) | 1.6.0 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-common/blob/v1.6.0/RELEASE-NOTES.md) |
| `gic400.library` | 1.5 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-gic400-library/blob/v1.5/RELEASE-NOTES.md) |
| `bcmpcie.library` | 2.0 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-pcie-library/blob/v2.0/RELEASE-NOTES.md) |
| `openpci.library` | 45.12 | bundled with `bcmpcie.library` |
| `xhci.device` | 5.1 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-xhci-driver/blob/v5.1/RELEASE-NOTES.md) |
| `genet.device` | 3.11 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-genet-driver/blob/v3.11/RELEASE-NOTES.md) |
| `nvme.device` | 1.1 | [RELEASE-NOTES.md](https://github.com/rondoval/emu68-nvme-driver/blob/v1.1/RELEASE-NOTES.md) |

---

## What the stack delivers

- **PCIe storage — `nvme.device`.** A PCIe NVMe block-storage driver with native
  Write Zeroes / TRIM, a full `nvmeadm` admin and diagnostics tool (SMART,
  self-test, format, sanitize, firmware update, logs) and an `nvmeinfo` helper.
  Units map 1:1 to namespaces. Installs to `DEVS:` with `nvmeadm` / `nvmeinfo`
  in `C:`.
- **USB 3.0 — `xhci.device`.** A SuperSpeed xHCI host driver for the onboard OTG
  controller and PCIe controllers (VL805), with USB 3.0 hubs, SuperSpeed
  devices, real-time isochronous audio, USB power management (U1/U2 LPM,
  USB 2.0 L1/BESL, LTM) and Multi-TT hub support.
- **Gigabit Ethernet — `genet.device`.** A SANA-II driver for the Pi's onboard
  Broadcom GENET MAC, with hardware statistics and the `genet-stats` viewer.
- **PCIe services — `bcmpcie.library`.** A BCM2711 root-complex driver exposing
  a typed, multi-vector interrupt API with MSI-X, alongside the
  `openpci.library` compatibility API and `lspci`.
- **Interrupt routing — `gic400.library`.** GIC-400 SPI routing that the PCIe and
  GENET paths build on.
- **Shared foundation — `emu68-common`.** DMA-reachable memory pools, a reset
  guard, a slab allocator, freestanding C runtime primitives, and a stack-wide
  debug backend used by every component.

---

## Stack-wide design

Themes that run through the whole stack:

- **Region-restricted DMA memory pools.** The `dma_mem` facility in
  `emu68-common` allocates DMA buffers only from Emu68 (Pi-DRAM) RAM that the
  Pi's PCIe / on-SoC DMA engines can actually reach, with a transport-agnostic
  reachability predicate driving bounce-buffer decisions. Chip RAM and
  Zorro/accelerator Fast RAM are correctly excluded. Used by `bcmpcie.library`,
  `genet.device`, and `nvme.device`.
- **Typed, multi-vector interrupts with MSI-X.** `bcmpcie.library` exposes a
  typed interrupt API (`AllocIntVectors` and friends) covering INTx, MSI and
  multi-vector MSI-X, with per-vector masking and typed error codes.
  `xhci.device` and `nvme.device` pick the best available type
  (MSI-X → MSI → INTx); MSI-X rescues drives whose single-message MSI is broken
  (for example the Micron 2300).
- **Reset guard.** DMA-capable drivers register a "prepare for reset" hook
  covering both the Ctrl-Amiga-Amiga keyboard reset-warning protocol and
  `ColdReboot()` (`C:Reboot`, Installer, …), quiescing their DMA engines before
  the Amiga resets.
- **ROM-ability.** A shared `emu68_rom_check` build step fails the build if any
  module carries writable `.data`/`.bss`, so every library and device in the
  stack is verified ROM-able.
- **Stack-wide debug backend.** A single `EMU68_DEBUG_BACKEND` build option
  (`pistorm` | `serial` | `off`) selects debug output for the whole stack;
  release builds compile diagnostics out entirely.
- **Toolchain portability.** The stack builds against NDK 3.2 (the target)and
  older pre-3.2 NDKs, at `-O3`, with `emu68-common` supplying
  the freestanding `memset`/`memcpy`/`memmove`/`memcmp` the
  `-ffreestanding -nostdlib` drivers need.

---

## Per-component summary

### `nvme.device` 1.1 — PCIe NVMe block storage
NVMe over the Emu68 PCIe path; units map 1:1 to namespaces. Standard block I/O
(`CMD_READ`/`CMD_WRITE`, TD64, newstyle 64-bit) with Fast-RAM bounce-buffering;
native `NSCMD_NVME_WRITE_ZEROES` / `NSCMD_NVME_TRIM`; `NSCMD_NVME_UNIT_INFO`
topology query; admin passthrough with per-device quirks and Host Memory Buffer.
Interrupts via MSI-X / MSI / INTx; region-restricted DMA pools; reset guard;
synchronous Flush on last unit close; asynchronous I/O-queue rebuild so
controller reset and recovery complete without deadlocking. Ships the `nvmeadm`
admin/diagnostics tool and the `nvmeinfo` helper. Requires `bcmpcie.library` 2.0
and `gic400.library`. Still a young storage driver — keep current backups.

### `xhci.device` 5.1 — USB 3.0 host
SuperSpeed xHCI host for the onboard OTG controller (unit 0) and PCIe
controllers such as the VL805 (units 1+). Handles USB 3.0 hubs and SuperSpeed
devices, USB 2.0/1.x devices, and real-time isochronous audio with slab-allocated
hot-path objects and a growing transfer ring. Power management covers USB 3.0
U1/U2 LPM, USB 2.0 hardware LPM (L1/BESL), Latency Tolerance Messaging and
Multi-TT hubs. Interrupts via MSI-X / MSI / INTx; a reset guard halts every
controller before a machine reset; SuperSpeed root ports are brought up with warm
resets; VL805 quirks are applied per controller; transaction errors are reported
with USB-correct codes for Poseidon. Poseidon-compatible HCD interface. Units 1+
require `bcmpcie.library` 2.0 in `LIBS:`; unit 0 does not.

### `genet.device` 3.11 — Gigabit Ethernet
SANA-II driver for the Raspberry Pi's onboard Broadcom GENET Gigabit MAC.
Interrupt-driven RX with a region-restricted DMA pool kept separate from
CPU-only metadata, an explicit DMA-reachability check on opener buffers, and a
reset guard that quiesces the GENET DMA engine before reset — so a soft reboot
while online no longer hangs the Amiga. Hardware MIB statistics, extended/special
stats and throughput sampling are exposed through SANA-II and the bundled
`genet-stats` viewer. Configurable through `ENV:genet.prefs`. Requires
`gic400.library`.

### `bcmpcie.library` 2.0 — PCIe root-complex services
Driver for the BCM2711 PCIe root complex used by Emu68/PiStorm. Provides a typed,
multi-vector interrupt-allocation API (`AllocIntVectors` / `AddIntVectorServer` /
`MaskIntVector` / …, LVOs -342…-378) covering INTx, MSI and multi-vector MSI-X,
with per-vector masking and typed error codes (`<libraries/bcmpcie_errors.h>`).
DMA buffers are served from region-restricted pools that only return
PCIe-reachable RAM, and the library refuses to initialise when no reachable
region exists. ROM-able. Ships alongside the `openpci.library` 45.12 compatibility
API and the `lspci` tool. The legacy single-vector `EnableMSI` / `pci_add_intserver`
calls remain for source compatibility but never select MSI-X.

### `emu68-common` 1.6.0 — shared support library
The foundation linked into every component. Supplies the `dma_mem`
DMA-reachability predicate and region pools, cache-line-aligned `dma_alloc`, an
O(1) slab allocator, the `reset_guard` facility, string/bit/timing helpers, and
the freestanding C runtime primitives (`memset`/`memcpy`/`memmove`/`memcmp`) the
`-nostdlib` drivers depend on. It also ships the CMake building blocks the rest of
the stack shares: the `emu68_rom_check` ROM-ability guard, the
`EMU68_DEBUG_BACKEND` debug selector, and the reusable component-versioning
workflow. Builds against NDK 3.2 and 3.9.

### `gic400.library` 1.5 — GIC-400 interrupt routing
Routes GIC-400 SPIs on the BCM2711, underpinning both the PCIe MSI/MSI-X
aggregation interrupt and per-device INTx lines, as well as the GENET interrupt.
Opened on demand by the drivers that need it (`bcmpcie.library`, `genet.device`).
ROM-able.

---

## Requirements & dependencies

- `xhci.device` units 1+ (PCIe controllers, e.g. the VL805) require
  `bcmpcie.library` 2.0 in `LIBS:`. Unit 0 (onboard OTG) does not.
- `nvme.device` requires `bcmpcie.library` 2.0 and `gic400.library`.
- `genet.device` requires `gic400.library`.
- The bundled archive ships mutually compatible versions of all of these, so a
  clean install of the whole stack satisfies every dependency. `xhci.device` and
  `nvme.device` open `bcmpcie.library` requesting version 2 and decline to start
  against an older 1.x library rather than misbehaving.
- Developers building against `emu68-common` should read its release notes for
  the current DMA-pool / slab / debug-backend API surface.

---

## Installation

Build and install the whole stack, then package it:

```sh
cmake -S . -B build
cmake --build build
cmake --build build --target package   # -> build/package/emu68-drivers-1.0.5.lha
```

No local toolchain? Use `./scripts/docker-build.sh --target package` instead, which
builds inside the cross-toolchain container (and provides the `lha` archiver).

Unpack the archive on the Amiga and run the bundled Commodore Installer script.
See the [project README](https://github.com/rondoval/emu68-driver-stack/blob/main/README.md)
for build details and per-component requirements.
