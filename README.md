# LineageOS 17.1 for the Raspberry Pi 3, continued

Local manifest to build LineageOS 17.1 (Android 10) for the Raspberry Pi 3 from public sources.

It started from KonstaKANG's [lineage-rpi](https://github.com/lineage-rpi) manifest ([Raspberry Pi 3](http://konstakang.com/devices/rpi3/LineageOS17.1), [Raspberry Pi 4](http://konstakang.com/devices/rpi4/LineageOS17.1)). That build is discontinued. Its public device tree also depends on a private repo (`vendor/konstakang`) for, among other things:

- the `/boot` mount point;
- the `/data` link;
- audio;
- the display mode.

Without that repo, an image built from the public tree resets back to the firmware's rainbow screen five seconds into the kernel.

This fork points six projects to branches that fix that and more:

| Project | Fork and branch | Changes |
|---|---|---|
| `device/brcm/rpi3` | [android_device_brcm_rpi3](https://github.com/Erica4fr/android_device_brcm_rpi3/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | `/data` by device path; display mode from `resolution.txt`; V3D kept active; wakelock; HDMI forced connected; boot log capture, adb over network, pstore and watchdog for debugging |
| `device/brcm/rpi-common` | [android_device_brcm_rpi-common](https://github.com/Erica4fr/android_device_brcm_rpi-common/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | `/boot` mount point; full VNDK; audio HAL for HDMI and the headphone jack; media codec list; software keymaster; feature list; navigation bar; display always on; Wi-Fi |
| `kernel/brcm/rpi-4.19` | [android_kernel_brcm_rpi](https://github.com/Erica4fr/android_kernel_brcm_rpi/commits/lineage-17.1-4.19-rpi3) `lineage-17.1-4.19-rpi3` | two brcmfmac NULL pointer panics; `merge_config.sh` with toybox; `nocomposite` for the vc4-kms-v3d overlay; debug config fragment |
| `packages/apps/Settings` | [android_packages_apps_Settings](https://github.com/Erica4fr/android_packages_apps_Settings/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | Developer options crash on devices without Wi-Fi |
| `external/minigbm` | [android_external_minigbm](https://github.com/Erica4fr/android_external_minigbm/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | YUV buffers (flexible YUV and YV12) for vc4, needed for video |
| `external/drm_hwcomposer` | [android_external_drm_hwcomposer](https://github.com/Erica4fr/android_external_drm_hwcomposer/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | upstream backport so it builds with the full VNDK |

Every commit message explains the problem, the change and how it was tested.

## Status

Tested on a Raspberry Pi 3 Model B v1.2 connected to a 1366x768 TV.

- **Works:**
  - boots to the home screen in about 70 s;
  - HDMI at the TV's native mode, with the navigation bar;
  - USB mouse;
  - Ethernet and Wi-Fi (BCM43430);
  - adb over the network;
  - sound over HDMI or the headphone jack;
  - music and video through the software decoders.
- **Not yet:**
  - Bluetooth, which is disabled on purpose;
  - SELinux enforcing: the build runs permissive.
- **Not tested:** the Pi 3 B+ and the Pi 4. `device/brcm/rpi-common` is shared with the Pi 4, so its changes reach that build too.

## Building

The host was Ubuntu 22.04 under WSL 2; the tree plus `out/` takes a little over 100 GB.

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --depth=1 --git-lfs -g default,-darwin
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/manifest_brcm_rpi.xml \
  https://raw.githubusercontent.com/Erica4fr/android_local_manifest/lineage-17.1-rpi3/manifest_brcm_rpi.xml
repo sync -c -j8

export LC_ALL=C
source build/envsetup.sh
lunch lineage_rpi3-userdebug
m kernel ramdisk systemimage vendorimage

cd device/brcm/rpi3
sudo bash mkimg.sh   # the script's shebang lacks the "!", so call bash explicitly
```

`mkimg.sh` writes `lineage-17.1-<date>-rpi3.img`, ready to flash to an SD card.

### What a current host needs

- **Ubuntu 22.04:** `lib32ncurses-dev` instead of `lib32ncurses5-dev`.
- **Python 2 for Mesa:** Mesa's code generators still run with Python 2, so you need `python2` as `/usr/bin/python`, plus `Mako<1.2` and `MarkupSafe<2` installed for it. Ubuntu 22.04 doesn't package Mako for Python 2; install it with pip for Python 2.7.
- **`export LC_ALL=C`:** the prebuilt flex and bison fail with the 22.04 locale.
- **Git LFS:** `external/chromium-webview/prebuilt/arm/webview.apk` lives in LFS. Without `--git-lfs`, the build fails at 99 % with `failed opening zip`. Running `git lfs pull` in that project also fixes it.
- **WSL 2:**
  - If DNS stops answering, set `generateResolvConf=false` in `/etc/wsl.conf` and add a nameserver.
  - `appendWindowsPath=false` keeps Windows tools such as Python out of the build's PATH.
  - Run scripts with `wsl.exe -e bash script.sh`: `wsl.exe -- bash -c '...'` expands `$VARIABLES` in the outer shell.
- **Existing checkouts:** before a `repo sync` that switches projects to these forks, commit or export any local changes. `repo sync --force-sync` can overwrite them.

## Debugging on the board

The Pi 3 has no USB device mode, so there is no adb over USB. These options go in `cmdline.txt` on the boot partition (all on its single line), and the build ignores them when they are absent:

| Option | Effect |
|---|---|
| `console=tty1` | Kernel console on HDMI. The kernel always includes VT and fbcon from `lineageos_rpi3_debug.config`. |
| `androidboot.debuglog=1` | Saves dmesg, logcat, properties, processes and memory stats to `/boot/logs/bootN` (1 to 9, rotating), synced every second. Also starts a hardware watchdog (`watchdogd 5 10`). |
| `panic=10 mem=767M ramoops.mem_address=0x2ff00000 ramoops.mem_size=0x100000 ramoops.console_size=0x80000 ramoops.record_size=0x20000` | After a panic or a hang, the board resets itself and the last kernel console is in `/sys/fs/pstore`. |
| `androidboot.adbnet=1` | adb over the network on port 5555, with `adb root`. Computers still have to be authorized; to skip the prompt for the build machine, build with `RPI_ADB_KEYS=~/.android/adbkey.pub`. |

`resolution.txt` on the boot partition sets the display mode (for example `1280x720` or `1366x768`).

For a serial console, connect a **3.3 V** USB-TTL adapter to GPIO14 (pin 8, the Pi's TX) and ground at 115200 8N1. `cmdline.txt` already has `console=serial0,115200`. Don't connect the adapter's TX line if it uses 5 V logic.

The debug options are for development only: don't use `androidboot.adbnet=1` on a network you don't trust.

## Credits

Based on [lineage-rpi](https://github.com/lineage-rpi) by KonstaKANG and on [LineageOS](https://github.com/LineageOS). Their commits keep their authorship; this fork adds commits on top of them.
