# LineageOS 23.2 Local Manifest for realme 12 Pro+ 5G (`coffee`)

Canonical `local_manifests` repository to sync and build LineageOS 23.2 (Android 16) for **realme 12 Pro+ 5G** (`coffee` / `RMX3840`, SM7435 / `parrot`) from source.

## Usage

```bash
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
git clone https://github.com/ortom-io/local_manifests -b lineage-23.2 .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```

### Proprietary Blobs

Proprietary vendor blobs (`vendor/realme/coffee`) are synced automatically from GitLab via `coffee.xml` (requires `--git-lfs` in `repo init`). Alternatively, you can extract them locally from a stock ColorOS / realme UI firmware dump:

```bash
cd device/realme/coffee
./extract-files.py /path/to/stock/dump
```

### Signing Keys

If building signed release builds, generate your own private keys following the [LineageOS Signing Builds Guide](https://wiki.lineageos.org/signing_builds) into `vendor/lineage-priv/keys`. Never commit private signing keys to a public repository.

### Build

```bash
source build/envsetup.sh
breakfast coffee
mka bacon
```

## Included Repositories

| Path | Repository | Branch | License |
| --- | --- | --- | --- |
| `device/realme/coffee` | [`android_device_realme_coffee`](https://github.com/ortom-io/android_device_realme_coffee) | `lineage-23.2` | Apache-2.0 |
| `vendor/realme/coffee` | [`proprietary_vendor_realme_coffee`](https://gitlab.com/Cr1stal157/proprietary_vendor_realme_coffee) | `lineage-23.2` | Proprietary |
| `kernel/realme/sm7435` | [`android_kernel_realme_sm7435`](https://github.com/ortom-io/android_kernel_realme_sm7435) | `lineage-23.2` | GPL-2.0 |
| `kernel/realme/sm7435-modules` | [`android_kernel_realme_sm7435-modules`](https://github.com/ortom-io/android_kernel_realme_sm7435-modules) | `lineage-23.2` | GPL-2.0 / BSD / Dual |
| `hardware/oplus` | [`android_hardware_oplus`](https://github.com/ortom-io/android_hardware_oplus) | `lineage-23.2` | Apache-2.0 |
| `hardware/qcom-caf/sm8450/audio/graphservices` | [`android_vendor_qcom_opensource_audioreach-graphservices`](https://github.com/ortom-io/android_vendor_qcom_opensource_audioreach-graphservices) | `lineage-23.2-ossi` | BSD-3-Clause |
| `hardware/qcom-caf/sm8450/audio/primary-hal` | [`android_hardware_qcom_audio-ar`](https://github.com/ortom-io/android_hardware_qcom_audio-ar) | `lineage-23.2-ossi` | Apache-2.0 / BSD |
| `hardware/qcom-caf/sm8450/display` | [`android_hardware_qcom_display`](https://github.com/ortom-io/android_hardware_qcom_display) | `coffee-ofp` | Apache-2.0 / BSD |
| `frameworks/av` | [`android_frameworks_av`](https://github.com/ortom-io/android_frameworks_av) | `lineage-23.2-fixes` | Apache-2.0 |
| `frameworks/base` | [`android_frameworks_base`](https://github.com/ortom-io/android_frameworks_base) | `lineage-23.2-fixes` | Apache-2.0 |
| `frameworks/libs/systemui` | [`android_frameworks_libs_systemui`](https://github.com/ortom-io/android_frameworks_libs_systemui) | `lineage-23.2-fixes` | Apache-2.0 |
| `packages/apps/Launcher3` | [`android_packages_apps_Launcher3`](https://github.com/ortom-io/android_packages_apps_Launcher3) | `lineage-23.2-fixes` | Apache-2.0 |
| `system/netd` | [`android_system_netd`](https://github.com/ortom-io/android_system_netd) | `lineage-23.2-ossi` | Apache-2.0 |
| `vendor/lineage` | [`android_vendor_lineage`](https://github.com/ortom-io/android_vendor_lineage) | `lineage-23.2` | Apache-2.0 |
