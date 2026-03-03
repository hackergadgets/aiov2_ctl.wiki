**aiov2_ctl** is designed to be used from the command line first.

The CLI gives you direct, low-level visibility into what the AIO v2 board is actually doing - power draw, GPIO state, and how individual peripherals affect the system in real time.

All power readings come from the battery rail, which means you’re seeing what the hardware is genuinely consuming, not what the OS thinks is happening.

---

## Status

```bash
aiov2_ctl --status
```

Prints a one‑shot snapshot of system state:

- GPIO power state for GPS, LoRa, SDR and USB
- Active power source (battery or AC)
- Battery charge percentage
- Charge / discharge direction
- Battery rail voltage, current and power

**Tip:**  
Use this first when diagnosing power or peripheral issues.

---

## Live Power Monitor

```bash
aiov2_ctl --power
```

Runs a live, full‑screen power display (updates every second).

Shows:
- Whether the system is running on battery or AC
- Battery percentage and charge direction
- Real‑time battery voltage, current and power draw

Exit with **Ctrl+C**.

**Tip:**  
Ideal for spotting transient spikes when enabling radios or USB devices.

---

## Watch Mode

```bash
aiov2_ctl --watch
```

Compact, single‑line live output suitable for SSH and tmux.

Displays:
- GPIO ON/OFF state for all peripherals
- Power source
- Battery state and percentage
- Current power draw

**Tip:**  
Best for long‑running observation while working in another pane.

---

## GPIO Control

```bash
aiov2_ctl GPS on
aiov2_ctl SDR off
```

Manually power peripherals via GPIO.

Available features:
- `GPS`
- `LORA`
- `SDR`
- `USB`

Changes take effect immediately.

**Tip:**  
Always power on the required module before launching related software.

---

## Rail Boot State Commands

Set per-feature rail state to apply at system boot:

```bash
aiov2_ctl --boot-rail <FEATURE> on
aiov2_ctl --boot-rail <FEATURE> off
aiov2_ctl --boot-rail <FEATURE> status
aiov2_ctl --boot-rails-status
```

Supported features:

- `GPS`
- `LORA`
- `SDR`
- `USB`

Examples:

```bash
aiov2_ctl --boot-rail SDR on
aiov2_ctl --boot-rail LORA off
aiov2_ctl --boot-rail SDR status
aiov2_ctl --boot-rails-status
```

Notes:

- `on/off` updates effective boot configuration used by the boot service.
- Settings are applied at startup by `aiov2-rails-boot.service`.

---

## Measure Power Delta

```bash
aiov2_ctl --measure SDR
```

Measures the **real power impact** of enabling or disabling a single hardware feature.

Unlike rail or USB estimates, this uses **battery current as the truth source**, which captures everything downstream: regulators, inefficiencies, startup spikes, and real load.

---

### What It Does

The measurement process is deliberately simple and repeatable:

1. Samples baseline battery power with the feature **OFF**
2. Toggles the feature **ON**
3. Waits for the system to settle
4. Samples battery power again
5. Reports the delta (Δ) in watts

This gives you a *net cost* of that feature under real-world conditions.

---

### Basic Example

```bash
aiov2_ctl --measure SDR
```

Typical output:

```
Measure: SDR (GPIO7)
Power source: Battery
Current state: OFF

Results
----------------
OFF: 3.21 W
ON : 3.87 W
Δ   +0.66 W
```

Interpretation:
- Enabling the SDR increases total system draw by ~0.66 W
- This includes the SDR itself **and** any supporting power overhead

---

### Available Sub‑Options

```bash
aiov2_ctl --measure <FEATURE> [--seconds N] [--interval S] [--settle S]
```

#### `--seconds N`
How long to sample power in each state.

- Default: `3`
- Use higher values for noisy loads (Wi‑Fi, SDR)

Example:
```bash
aiov2_ctl --measure SDR --seconds 6
```

#### `--interval S`
Time between individual samples (seconds).

- Default: `0.2`
- Lower values = more samples, slightly noisier
- Higher values = smoother averages

Example:
```bash
aiov2_ctl --measure USB --interval 0.5
```

#### `--settle S`
Delay after toggling the feature before sampling begins.

- Default: `1`
- Useful for radios and USB devices that spike briefly on startup

Example:
```bash
aiov2_ctl --measure GPS --settle 2
```

---

### Feature‑Specific Tips

**SDR**
- Expect higher deltas when actively receiving
- Ensure no other SDR application is running
- Allow time to settle before sampling

**LoRa**
- Extremely low idle draw
- Deltas may sit near the noise floor unless transmitting

**GPS**
- Initial lock can spike power briefly
- Longer settle times give more representative readings

**USB**
- Captures *everything* on the USB rail
- Useful for diagnosing brownouts and instability

---

### Interpreting Results

- **< 0.05 W**  
  Below the noise floor. Treat as zero.

- **0.05 – 0.2 W**  
  Very low‑power peripheral or idle radio.

- **0.3 – 1.0 W**  
  Active radios, SDR, or USB devices.

- **> 1.0 W**  
  Sustained heavy load or combined peripherals.

---

### Best Practices

- Run on **battery**, not AC  
  Charging masks real consumption.

- Close background applications  
  Especially SDR, GPS, and radio services.

- Repeat measurements  
  Consistency matters more than single readings.

- Trust direction as well as magnitude  
  The sign (+/–) tells you whether the feature adds or removes load.

---

### Why This Exists

This mode exists to answer practical questions:

- What does this feature *actually* cost?
- Why does enabling Bluetooth cause instability?
- Is a brownout software or power‑budget related?

If the battery current says it happened — it happened.


---

## GUI

```bash
aiov2_ctl --gui
```

Launches the system tray interface.

- Right‑click: toggle peripherals, view power
- Left‑click: compact status window
- Updates once per second

---

## Autostart

```bash
aiov2_ctl --autostart
aiov2_ctl --no-autostart
```

Enable or disable GUI autostart on login (user‑level).

---

## Help

```bash
aiov2_ctl --help
```

Prints the full command reference and post‑install tips.

---

## Notes on Power Accuracy

- Battery current is the truth source
- USB rail and reported adapter values are ignored
- Short spikes matter more than averages
- Noise floor is approximately **±0.05 W**