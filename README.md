# OnePlus Ace 6 ktm Android device tree

## Working

- [X] Display
- [X] Touch (Even in FastbootD)
- [X] Decryption
- [X] Flashing
- [X] Backup & Restore
- [X] MTP/OTG Storage
- [X] ADB/FastbootD
- [X] Factory Reset
- [X] Vibrator
- [X] Display & Vibration Settings
- [X] Wi-Fi
- [X] Haptics and flashlight
- [X] Adreno 830 recovery rendering with matching Gen8 firmware
- [X] Audio (AGM/PAL) using the installed OnePlus Ace 6 stock partitions
- [X] Mobile data (CN NV backing) via `aera-cellular-provider`

## Not working

- [ ] TMS secure-element service runtime start (binary present, SELinux seclabel pending)

# How To Build

```
cd ~/android/AERA_16.0
source build/envsetup.sh
lunch twrp_ktm-eng
mka adbd recoveryimage
```

The output is written to `out/target/product/ktm/`.
