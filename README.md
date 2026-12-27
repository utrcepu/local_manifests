# Local Manifests — Xiaomi Redmi Pad SE (`xun`) LineageOS 24.0

Manifest lokal khusus **LineageOS 24.0 (Android 17 / `cp2a`)** untuk Xiaomi Redmi Pad SE (`xun`).

**100% *self-contained*:** cukup 1× `repo sync` tanpa patch manual maupun symlink manual. Seluruh 8 patch upstream di-host di branch **`lineage-24.0-xun`** pada fork `utrcepu/*`, dan 3 symlink SM6225 AudioReach dibuat otomatis via `<linkfile>`. Lihat [PATCHES_LOS24.md](PATCHES_LOS24.md) sebagai referensi rebase.

## Cara Menggunakan

```bash
mkdir -p lineage-24.0/.repo/local_manifests
cd lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
curl -fsSL https://raw.githubusercontent.com/utrcepu/local_manifests/lineage-24.0/xun.xml \
  -o .repo/local_manifests/xun.xml
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune -j4
```
