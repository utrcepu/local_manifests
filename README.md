# Local Manifests — Xiaomi Redmi Pad SE (`xun`) LineageOS 24.0

Manifest lokal khusus **LineageOS 24.0 (Android 17 / `cp2a`)** untuk Xiaomi Redmi Pad SE (`xun`).

> **Catatan:** Jangan override `LineageOS/android_hardware_qcom-caf_common` agar platform lain di tree `lineage-24.0` tetap utuh.

## Cara Menggunakan

```bash
mkdir -p lineage-24.0/.repo/local_manifests
cd lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
curl -fsSL https://raw.githubusercontent.com/utrcepu/local_manifests/lineage-24.0/xun.xml \
  -o .repo/local_manifests/xun.xml
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune -j4
```
