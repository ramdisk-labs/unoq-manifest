# unoq-manifest

Build instructions for the **Arduino UNO Q** (Qualcomm QRB2210/QCM2290
"bengal") Android bring-up. Kernel and AOSP are two separate `repo`
workspaces (standard Android architecture -- the kernel builds with
Bazel/Kleaf, AOSP builds with Soong/Make, and they're released on
independent cycles). This mirrors exactly what the `aosp-build` CI job
does, just run by hand.

## 0. Set up the workspace

`kernel/` and `aosp/` live as siblings under one top-level directory:

```
mkdir unoq && cd unoq
```

## 1. Build the kernel

```
mkdir kernel && cd kernel
repo init -u https://android.googlesource.com/kernel/manifest -b common-android17-6.18 --depth=1
repo sync -j4 2>&1 | tee repo-sync.log
cd common
git remote add unoq https://github.com/ramesh-miriyala/unoq-kernel.git
git fetch unoq
git checkout unoq/main
cd ..
tools/bazel build //common:unoq_dist 2>&1 | tee bazel-build.log

# copy kernel artifacts
bazel-bin/common/unoq_dist --destdir="$(pwd)/kernel-artifacts" --wipe_destdir
```

## 2. Build AOSP, with the kernel wired in

```
mkdir aosp && cd aosp
repo init -u https://android.googlesource.com/platform/manifest -b android-17.0.0_r1 --depth=1
curl -o .repo/local_manifests/default.xml -L --create-dirs https://raw.githubusercontent.com/ramdisk-labs/unoq-manifest/main/default.xml
repo sync -j4 2>&1 | tee repo-sync.log

# copy kernel artifacts to aosp device folder
mkdir -p device/qualcomm/unoq/kernel
cp ../kernel/kernel-artifacts/*.ko device/qualcomm/unoq/kernel/
cp ../kernel/kernel-artifacts/Image device/qualcomm/unoq/kernel/Image
cp ../kernel/kernel-artifacts/*.dtb device/qualcomm/unoq/kernel/

source build/envsetup.sh
lunch aosp_unoq-trunk_staging-userdebug
m bootimage vendorimage systemimage vendor_dlkmimage superimage -j$(nproc) 2>&1 | tee build.log
```

## 3. Flash the build

`repo sync` copies `flash.sh` to the AOSP root (the flash kit is in `device/qualcomm/unoq/flash`).
Put the board in EDL mode and run it from the AOSP root:

1. Remove **all** power from the board, short the **JCTL** jumper pins and keep them shorted.
2. Connect **only** the USB-C cable to this PC (`lsusb | grep 05c6:9008` must show the board).
3. Stop anything that grabs the board's USB port: `sudo systemctl stop ModemManager`, serial terminals.

```
sudo apt install -y python3 dosfstools mtools kmod usbutils   # once
sudo ./flash.sh                 # ~10 min; --no-verify skips the read-back (~5 min)
```

It makes `efi.img` (systemd-boot, kernel, initrd with all modules, DTB) and `super.img` from
`out/target/product/unoq`, then writes the boot firmware, partition table, `efi` and `super`, wipes
`metadata`/`userdata` and reads everything back. It works whatever is on the board (Arduino Debian,
Yocto, an older Android, blank) and keeps the board's calibration data (`persist`, `devinfo`).

Then unplug USB, **remove the JCTL jumper**, connect the HDMI hub (with its power supply), monitor and
mouse, and power on. The first boot takes 3-4 minutes.

No build? The prebuilt flash package is on the
[Releases](https://github.com/ramdisk-labs/unoq-manifest/releases) page.
