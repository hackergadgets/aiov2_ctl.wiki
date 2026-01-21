This page pulls together practical OS-level notes, quirks, and recommendations for the uConsole, specifically in support of the AIO v2 hardware and tooling.

---

## ClockworkPi-Trixie-6.12.y (Rex’s Image)

This is currently our **recommended Debian-based image** for uConsole.

For **downloads, updates, changelogs, and support**, always refer to Rex’s original forum thread:

➡ https://forum.clockworkpi.com/t/trixie-6-12-y-for-the-uconsole-and-devterm/19457

That thread is the authoritative source for this image.

### Raspberry Pi Imager Warning

⚠ **Do not apply custom settings in Raspberry Pi Imager** when flashing this image.

Doing so can cause the system to **fail to boot**, particularly on **CM5 Lite** modules. **Always flash the image _as-is_.**

---

## CM5 Lite SD Boot Issues (Important)

If you are using a **CM5 Lite** and experience SD card boot failures or instability, this is **almost always EEPROM-related**.

### Requirements

- CM5 firmware **newer than 2025-01-06**
- Raspberry Pi Imager **must NOT** be used with custom settings
  - Applying custom settings can make the image unbootable

### Check firmware version

```bash
vcgencmd version
```

### Update EEPROM

```bash
sudo rpi-eeprom-update
```

### Edit EEPROM configuration

```bash
sudo rpi-eeprom-config -e
```

**Back up the existing configuration**, then replace it with:

```
[all]
BOOT_UART=1

# Switch off PMIC outputs on HALT
POWER_OFF_ON_HALT=1

# Default BOOT_ORDER for provisioning
# SD -> NVMe -> USB -> Network
BOOT_ORDER=0xf461

# Try boot on SDCard repeatedly
SD_BOOT_MAX_RETRIES=2

# Slow down SDCard SDR Mode on bootloader
SD_QUIRKS=1
```

Save, exit, and reboot.