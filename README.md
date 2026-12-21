# LineageOS 17.1 for the Raspberry Pi 3, continued

Local manifest to build LineageOS 17.1 (Android 10) for the Raspberry Pi 3 from public sources.

**Status: paused since December 2026.** The image does what it was made for. The write-ups, an install guide and the scripts used to build and check images are in [rpi3-android10-bsp](https://github.com/Erica4fr/rpi3-android10-bsp).

It started from KonstaKANG's [lineage-rpi](https://github.com/lineage-rpi) manifest ([Raspberry Pi 3](http://konstakang.com/devices/rpi3/LineageOS17.1), [Raspberry Pi 4](http://konstakang.com/devices/rpi4/LineageOS17.1)). That build is discontinued. Its public device tree also depends on a private repo (`vendor/konstakang`) for, among other things:

- the `/boot` mount point;
- the `/data` link;
- audio;
- the display mode.

Without that repo, an image built from the public tree resets back to the firmware's rainbow screen five seconds into the kernel.

This fork points thirteen projects to branches that fix that and more:

| Project | Fork and branch | Changes |
|---|---|---|
| `device/brcm/rpi3` | [android_device_brcm_rpi3](https://github.com/Erica4fr/android_device_brcm_rpi3/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | `/data` by device path; display mode from `resolution.txt`; HDMI forced connected and composite output off; V3D kept active; wakelock; Bluetooth through the kernel driver and the btlinux HAL; 384 MB of CMA, 64 MB for the GPU firmware and a 16:9 wallpaper; video on vc4 overlay planes; debug options: boot logs on the SD card, adb over the network, pstore and a watchdog |
| `device/brcm/rpi-common` | [android_device_brcm_rpi-common](https://github.com/Erica4fr/android_device_brcm_rpi-common/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | `/boot` mount point; full VNDK; audio HAL for HDMI and the headphone jack, A2DP and USB microphones; media codec list; software keymaster; feature list; navigation bar; display always on; Wi-Fi, and a Wi-Fi hotspot with its downloads shaped; USB webcams; no modem; su, an SSH server and init.d on debuggable builds; function keys and the right mouse button as Android buttons; landscape kept for portrait apps |
| `kernel/brcm/rpi-4.19` | [android_kernel_brcm_rpi](https://github.com/Erica4fr/android_kernel_brcm_rpi/commits/lineage-17.1-4.19-rpi3) `lineage-17.1-4.19-rpi3` | two brcmfmac NULL pointer panics; Bluetooth through `hci_bcm`, with UART fixes; all RAM as low memory; a ramoops region; the vc4 line buffer size and PixelValve FIFO threshold (backports); `fq_codel`; `nocomposite` for the vc4-kms-v3d overlay; `merge_config.sh` with toybox; a debug config fragment |
| `packages/apps/Settings` | [android_packages_apps_Settings](https://github.com/Erica4fr/android_packages_apps_Settings/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | Developer options crash on devices without Wi-Fi; Root access option; SSH server switch |
| `external/minigbm` | [android_external_minigbm](https://github.com/Erica4fr/android_external_minigbm/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | YUV buffers (flexible YUV and YV12) and camera buffers for vc4 |
| `external/drm_hwcomposer` | [android_external_drm_hwcomposer](https://github.com/Erica4fr/android_external_drm_hwcomposer/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | upstream backports: builds with the full VNDK, and imports multi-plane YUV buffers so video can use overlay planes |
| `packages/apps/Camera2` | [android_packages_apps_Camera2](https://github.com/Erica4fr/android_packages_apps_Camera2/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | external (USB) cameras, an upstream backport; no crash when there is no camera |
| `frameworks/av` | [android_frameworks_av](https://github.com/Erica4fr/android_frameworks_av/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | cameraserver race with the external camera provider, an upstream fix ported |
| `hardware/interfaces` | [android_hardware_interfaces](https://github.com/Erica4fr/android_hardware_interfaces/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | the external camera provider no longer aborts when cameraserver dies |
| `frameworks/native` | [android_frameworks_native](https://github.com/Erica4fr/android_frameworks_native/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | the right mouse button as Back, behind `ro.input.right_button_back` |
| `external/openssh` | [android_external_openssh](https://github.com/Erica4fr/android_external_openssh/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | `StrictModes no`, so sshd accepts keys under `/data` |
| `external/su` | [android_system_extras_su](https://github.com/Erica4fr/android_system_extras_su/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | the LineageOS 17.0 su and its daemon, adapted to 17.1 |
| `vendor/brcm` | [proprietary_vendor_brcm](https://github.com/Erica4fr/proprietary_vendor_brcm/commits/lineage-17.1-rpi3) `lineage-17.1-rpi3` | two unused Android Things graphics libraries removed; the Wi-Fi and Bluetooth firmware licences installed next to the firmware and on the boot partition |

Every commit message explains the problem, the change and how it was tested.

## Status

Tested on a Raspberry Pi 3 Model B v1.2 connected to a 1366x768 TV.

- **Works:**
  - boots to the home screen in about 70 s;
  - HDMI at 1280x720 by default or the mode in `resolution.txt`, with the navigation bar; video on overlay planes;
  - USB keyboard and mouse, with the function keys and the right mouse button as Android buttons;
  - Ethernet, Wi-Fi (BCM43430) and a Wi-Fi hotspot;
  - Bluetooth, including A2DP audio;
  - sound over HDMI, the headphone jack or Bluetooth; USB microphones;
  - USB (UVC) webcams;
  - music and video through the software decoders, with Widevine L3;
  - root access, a local terminal and an SSH server from Developer options;
  - init.d scripts at boot.
- **Not yet:**
  - SELinux enforcing: the build runs permissive;
  - hardware video decoding;
  - IR remotes, a DAC, an RTC or the official camera and touchscreen: the drivers are in the kernel, but they were never tested for lack of hardware.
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
sudo bash mkimg.sh
```

`mkimg.sh` writes `lineage-17.1-<date>-rpi3.img`, ready to flash to an SD card.

[rpi3-android10-bsp/scripts](https://github.com/Erica4fr/rpi3-android10-bsp/tree/main/scripts) wraps those steps: `build.sh` keeps the full log, `make-image.sh` runs `mkimg.sh`, `check-image.sh` looks inside the image for every fix, `debug-image.sh` adds the debug options below and `compress.sh` makes the `.xz`. For an image you will share, build with no trusted adb key and a neutral host name:

```bash
RPI_ADB_KEYS=none BUILD_HOSTNAME=android-build scripts/build.sh build
sudo scripts/make-image.sh ~/android/lineage
sudo scripts/check-image.sh ~/android/images/lineage-17.1-<date>-rpi3.img ~/android/lineage
```

`check-image.sh` prints `adb_keys: none built in` when no computer's key is in the image.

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

The Pi 3 has no USB device mode, so there is no adb over USB. These options go in `cmdline.txt` on the boot partition (all on its single line), and the build ignores them when they are absent. `debug-image.sh` adds all of them:

| Option | Effect |
|---|---|
| `console=tty1` | Kernel console on HDMI. The kernel always includes VT and fbcon from `lineageos_rpi3_debug.config`. |
| `androidboot.debuglog=1` | Saves dmesg, logcat, properties, processes and memory stats to `/boot/logs/bootN` (1 to 9, rotating), synced every second. Also starts a hardware watchdog (`watchdogd 5 10`). |
| `panic=10` | After a panic or a hang, the board resets itself; the last kernel console is then in `/sys/fs/pstore`, from the ramoops region the device tree reserves. |
| `androidboot.adbnet=1` | adb over the network on port 5555, with `adb root`. Computers still have to be authorized; to skip the prompt for the build machine, build with `RPI_ADB_KEYS=~/.android/adbkey.pub` (`build.sh` does it by default). Don't share an image built that way. |

`resolution.txt` on the boot partition sets the display mode (for example `1280x720` or `1366x768`); empty or missing uses the display's preferred mode.

For a serial console, connect a **3.3 V** USB-TTL adapter to GPIO14 (pin 8, the Pi's TX) and ground at 115200 8N1. `cmdline.txt` already has `console=serial0,115200`. Don't connect the adapter's TX line if it uses 5 V logic.

The debug options are for development only: don't use `androidboot.adbnet=1` on a network you don't trust.

## Credits

Based on [lineage-rpi](https://github.com/lineage-rpi) by KonstaKANG and on [LineageOS](https://github.com/LineageOS). Their commits keep their authorship; this fork adds commits on top of them.
