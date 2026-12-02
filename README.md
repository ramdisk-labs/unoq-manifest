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
git remote add unoq https://github.com/ramdisk-labs/unoq-kernel.git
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

source build/envsetup.sh
lunch aosp_unoq-trunk_staging-userdebug
m bootimage vendorimage systemimage vendor_dlkmimage -j$(nproc) 2>&1 | tee build.log
```

The kernel copy above has to happen **before** `m` runs -- `device.mk`
expects those files to already exist at build time, and nothing in the
AOSP tree itself generates them.

`unoq-kernel` and `unoq-mesa` are currently private repos, so both the
kernel's `git fetch unoq` and `repo sync`'s fetch of `unoq-mesa` need
credentials with read access (an HTTPS token or SSH key, e.g. via a git
credential helper) -- a plain anonymous fetch will fail.

Outputs land in `out/target/product/unoq/`: `boot.img`, `vendor.img`,
`system.img`, `vendor_dlkm.img`.

(Building the full `droid`/`m` target instead of the four images above also
works, but takes much longer and isn't necessary just to get a flashable
kernel + core partitions.)

## Firmware

Not vendored in the device tree beyond what `device.mk` actually needs
(`qcm2290/`, `a702_sqe.fw`, `ath10k/`, `qca/`). See the device tree's own
`proprietary/LICENSES/` for the terms those files ship under.

## Status

Kernel and AOSP both build successfully as of the latest CI run. `boot.img`
and `vendor_dlkm.img` are produced from a prebuilt kernel `Image` + board
modules copied in from the separate kernel build (see above), and
`vendor.img`'s GLES/Vulkan libs from the separate `unoq-mesa` build --
none of these are integrated into a single `repo sync`, by design (see
"two separate workspaces" note above). Known-dark subsystems: remoteproc
adsp/cdsp, dwc3 USB, Wi-Fi -- check `unoq-kernel`'s commit history for
current bring-up state.
