# Patch Upstream & Symlink Tambahan — LineageOS 24.0 (`xun`, SM6225)

Daftar perubahan kecil di luar 4 repo `utrcepu/*` (`device/xiaomi/xun`, `device/xiaomi/xun-kernel`, `vendor/xiaomi/xun`, `device/xiaomi/sepolicy`) yang diperlukan saat membangun **LineageOS 24.0 (Android 17 / `cp2a`, `CP2A.260605.016`)** untuk Xiaomi Redmi Pad SE (`xun`).

## 1. Symlink & `graphservices` di `hardware/qcom-caf/sm6225/`

```bash
ln -s ../common/os_pickup_qssi.bp      hardware/qcom-caf/sm6225/Android.bp
ln -s ../common/os_pickup.mk           hardware/qcom-caf/sm6225/Android.mk
ln -s ../../common/os_pickup_audio-ar.mk hardware/qcom-caf/sm6225/audio/Android.mk
```

Salin `hardware/qcom-caf/sm8550/audio/graphservices/` (tanpa `.git`) ke `hardware/qcom-caf/sm6225/audio/graphservices/`, lalu hapus blok `defaults: ["android_hardware_qtiaudio_config_defaults"],` pada 5 file berikut:
- `acdb/Android.bp` (`libar-acdb`, `libats`)
- `ar_osal/Android.bp` (`liblx-osal`)
- `ar_util/Android.bp` (`liblx-ar_util`)
- `gpr/Android.bp` (`libar-gpr`)
- `gsl/Android.bp` (`libar-gsl`)

## 2. Patch 9 Repo Upstream / Eksternal

1. **`hardware/qcom-caf/common/qcom_defs.mk`** — pindahkan `bengal` ke `UM_5_15_LEGACY_FAMILY` ketika `TARGET_ENFORCES_QSSI` tidak kosong.
2. **`hardware/qcom-caf/common/BoardConfigQcom.mk`** — tambahkan `$(UM_5_15_LEGACY_FAMILY)` ke 8 filter platform (`UM_PLATFORMS`, `QSSI_SUPPORTED_PLATFORMS`, `drmpp`, `gralloc4`, `TARGET_USES_QCOM_AUDIO_AR`, `GRALLOC_USAGE_PRIVATE_HEIF_VIDEO`, `old_rmnet_data`, `TARGET_GRALLOC_HANDLE_HAS_*`, `vendor/qcom/opensource/display`, `st-hal-ar-legacy`) dan set `QCOM_HARDWARE_VARIANT := sm6225`.
3. **`vendor/lineage/config/common_mobile.mk`** — ubah `=` menjadi `?=` pada `ro.config.notification_sound` dan `ro.config.alarm_alert` agar default suara RiceDroid dari `device/xiaomi/xun` tidak tertimpa.
4. **`vendor/qcom/opensource/audio-hal/st-hal-ar-legacy/Android.bp`** — tambahkan `imports: ["hardware/qcom-caf/sm6225", "vendor/xiaomi/xun"]` pada `soong_namespace`.
5. **`device/qcom/sepolicy_vndr/sm6225/`**:
   - `generic/vendor/common/genfs_contexts`: komentari `genfscon sysfs /class/typec` (sudah dilabeli `sysfs_typec` di platform sepolicy `202604`).
   - `generic/vendor/common/seapp_contexts`: komentari entri duplikat `com.qualcomm.qti.poweroffalarm` (`vendor_poweroffalarm_app`) karena sudah didefinisikan sebagai `coredomain` (`vendor_qti_poweroffalarm_app`) di `device/qcom/sepolicy/generic/private/seapp_contexts:96` (wajib untuk SELinux Treble Labeling `BOARD_API_LEVEL >= 202604`).
6. **`hardware/qcom-caf/sm6225/audio/agm/`** — perbaiki format `%ld` → `%lld` dengan cast `(long long)` untuk `int64_t` di target 32-bit `arm` pada `plugins/tinyalsa/src/agm_compress_plugin.c:146` dan `plugins/tinyalsa/src/agm_pcm_plugin.c:368`.
7. **`hardware/qcom-caf/sm6225/display/libvmmem/Android.bp`** — nonaktifkan stub `libvmmem` & `libvmmem_headers` agar menggunakan `vendor/qcom/opensource/libvmmem` (root namespace).
8. **`packages/apps/Settings/src/com/android/settings/applications/appcompat/UserAspectRatioDetails.java`** — perbaiki NPE pada `launchApplication()` dengan mengecek `launchIntent != null` sebelum memanggil `.addFlags(...)`.
9. **`frameworks/base`** — perbaikan Screen Record pada layar `16:10` (`1200×1920`) dengan codec `can-swap-width-height="1"` (`max="1920x1088"`):
   - `packages/SystemUI/src/com/android/systemui/screenrecord/ScreenMediaRecorder.java`: *binary search* ukuran maksimal yang didukung decoder & encoder (`1088×1740` / `1742×1088`) serta guard `mTempAudioFile != null` saat muxing.
   - `packages/SystemUI/src/com/android/systemui/screenrecord/service/ScreenRecordingService.kt`: hanya menyimpan `recordingContext` bila `startRecording()` mengembalikan `true` agar kegagalan start tidak menghasilkan file 0 byte / `NullPointerException`.

## Catatan Penting
- `vendor/xiaomi/xun` menggunakan `libprotobuf-cpp-full-21.7` dan `libprotobuf-cpp-lite-3.9.1-vendorcompat` langsung dari `hardware/lineage/compat`.
- `device/xiaomi/xun/shims/libwfd_audio_shim.cpp` menyediakan trampoline 3-argumen `AudioSystem::setDeviceConnectionState` → overload 4-argumen `libaudiobase.so` (`deviceSwitch = false`) untuk `libwfdservice.so`.
- `libwfdmmsrc_system.so` menambahkan `DT_NEEDED: libaudiobase.so` agar `check_elf_file` Android 17 dan bionic linker menemukan simbol `AudioSystem`.
- Kunci signing privat (`vendor/lineage-priv/keys/*.pk8`) **tidak pernah** di-push ke GitHub.
