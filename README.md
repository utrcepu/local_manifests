# Local Manifests — Xiaomi Redmi Pad SE (`xun`) LineageOS 24.0

Manifest lokal khusus **LineageOS 24.0 (Android 17 / `cp2a`)** untuk Xiaomi Redmi Pad SE (`xun`).

- Halaman rilis & panduan: **[utrcepu.github.io](https://utrcepu.github.io/)**
- Unduhan build terbaru (`r5`): **[GitHub Releases](https://github.com/utrcepu/android_device_xiaomi_xun/releases)**

**100% *self-contained*:** cukup 1× `repo sync` tanpa patch manual maupun symlink manual. Seluruh **9 fork upstream** di-host di branch **`lineage-24.0-xun`** pada `utrcepu/*` (termasuk fix Screen Record di `android_frameworks_base`), dan 3 symlink SM6225 AudioReach dibuat otomatis via `<linkfile>`. Lihat [PATCHES_LOS24.md](PATCHES_LOS24.md) sebagai referensi rebase.

## Cara Build

```bash
mkdir -p lineage-24.0/.repo/local_manifests && cd lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
curl -fsSL https://raw.githubusercontent.com/utrcepu/local_manifests/lineage-24.0/xun.xml \
  -o .repo/local_manifests/xun.xml
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune -j4
source build/envsetup.sh
lunch lineage_xun-cp2a-userdebug
m bacon -j6
```

## Repositori Utama

- [android_device_xiaomi_xun](https://github.com/utrcepu/android_device_xiaomi_xun) (`lineage-24.0`) — device tree + [CHANGELOG.md](https://github.com/utrcepu/android_device_xiaomi_xun/blob/lineage-24.0/CHANGELOG.md)
- [android_device_xiaomi_xun-kernel](https://github.com/utrcepu/android_device_xiaomi_xun-kernel) (`lineage-24.0`) — prebuilt GKI `5.15.178` & modul sentuh
- [android_vendor_xiaomi_xun](https://github.com/utrcepu/android_vendor_xiaomi_xun) (`lineage-24.0`) — blob `OS2.0.209.0`, Dolby & firmware sentuh
- [android_device_xiaomi_sepolicy](https://github.com/utrcepu/android_device_xiaomi_sepolicy) (`lineage-24.0`) — SEPolicy Android 17 (`202604`)
