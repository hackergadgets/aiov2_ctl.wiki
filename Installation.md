This page covers getting **aiov2_ctl** installed and kept up to date.  
The goal is a clean, system‑level install that behaves like a native utility, not a one‑off script.

---

## Requirements

- **Debian Trixie** (recommended and tested)
- **Python 3.10+**
- **sudo access**
- **uConsole with AIO v2 board** installed


Install required system packages:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-pyqt6 git
```

Notes:
- Other Debian-based systems *may* work, but Trixie is the reference platform.
- Power and GPIO features require the AIO v2 hardware to be present.

---

## Install

From the project directory:

```bash
sudo python3 aiov2_ctl.py --install
```

This will:

- Install required Python dependencies (system-wide)
- Copy `aiov2_ctl` to `/usr/local/bin`
- Install icons and assets to `/usr/local/share/aiov2_ctl`
- Install Bash tab completion

Once complete, open a **new shell** so tab completion is available.

Quick sanity check:

```bash
aiov2_ctl --status
```

---

## Updating

To pull the latest version and reinstall:

```bash
aiov2_ctl --update
```

This:
- Runs a fast‑forward `git pull`
- Re-runs the installer with sudo
- Preserves your existing setup

Do **not** run `--update` with sudo directly.

---

## GUI Autostart

Enable the tray GUI to start automatically on login:

```bash
aiov2_ctl --autostart
```

Disable it again:

```bash
aiov2_ctl --no-autostart
```

Details:
- Uses standard XDG autostart (`~/.config/autostart`)
- Starts a few seconds after login
- Safe to enable and disable repeatedly

---

## After Install

Most users will want to:

- Enable GUI autostart:
  ```bash
  aiov2_ctl --autostart
  ```
- Install the optional radio / GNSS apps:
  ```bash
  sudo aiov2_ctl --add-apps
  ```
- Reboot once to ensure everything is cleanly initialised

