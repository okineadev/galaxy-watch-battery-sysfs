# Galaxy Watch Battery Control via `sysfs`

An unofficial, field-by-field reference for the Samsung `power_supply` class on a **rooted Galaxy Watch 7** (Exynos W1000, `sec-battery` driver). It documents every node exposed under `/sys/class/power_supply`, the units each value uses, which fields are writable, and what the dangerous ones actually do.

> [!WARNING]
> This is **not** an official Samsung document. Writing to these nodes can stop charging, disable thermal protection, or power the watch off (ship mode). Everything here is provided for research and educational purposes. You are responsible for your own device.

> [!NOTE]
> `power_supply` sysfs is **not a stable ABI**. Node names, units, and behaviour can change between kernel builds. Values shown are a live snapshot from one device and will drift over time.

---

## Table of Contents

- [Overview](#overview)
- [Tested Environment](#tested-environment)
- [Prerequisites](#prerequisites)
- [Conventions](#conventions)
- [Node Layout](#node-layout)
- [battery Node Reference](#battery-node-reference)
- [Other power_supply Devices](#other-power_supply-devices)
- [Deep Dive: Cycle Count](#deep-dive-cycle-count)
- [Deep Dive: Ship Mode](#deep-dive-ship-mode)
- [Deep Dive: Factory Mode](#deep-dive-factory-mode)
- [Deep Dive: Store Mode](#deep-dive-store-mode)
- [Practical Recipes](#practical-recipes)
- [Monitoring](#monitoring)
- [Safety and Persistence](#safety-and-persistence)
- [How This Was Derived](#how-this-was-derived)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Android exposes batteries and chargers through the kernel `power_supply` class. Each supply is a directory under `/sys/class/power_supply/<name>/`, and each attribute is a small file. On Samsung wearables the main node is `battery`, implemented by the out-of-tree `sec-battery` driver, which aggregates data from the PMIC charger (`s2mpw05-charger`), the fuel gauge (`s2mpw05-fuelgauge`), and the wireless receiver (`wpc` / `wireless`).

Most attributes are **read-only telemetry**. A handful of `batt_*` / `wc_*` / `*_mode` files are **write hooks** that drive the charger, the wireless receiver, or the battery-protection logic.

---

## Tested Environment

| Item | Value |
|---|---|
| Device | Samsung Galaxy Watch 7 |
| Model | SM-L310 |
| Codename | `fresh7bl` |
| SoC | Exynos W1000 |
| Kernel | `6.1.134-android14-11` |
| Battery driver | `sec-battery` (Samsung) |
| Charger / FG | `s2mpw05-charger`, `s2mpw05-fuelgauge` |
| Platform | `erd5535` |
| Battery | Li-ion, ~284 mAh |
| Access | Rooted (Magisk) + ADB over Wi-Fi |
| Snapshot state | On an authenticated 5 W wireless charger, 100 %, 38.3 °C |

---

## Prerequisites

- Root on the watch (Magisk or equivalent), because most paths are `root`-owned.
- ADB enabled. On Wear OS this is usually **Developer options → ADB debugging**, plus **Wireless debugging** for pairing.
- Connect over TCP:

```bash
adb connect <watch-ip>:<port>
adb devices
```

- Every command below assumes root. Use either form:

```bash
adb shell "su -c 'cat /sys/class/power_supply/battery/capacity'"
adb shell "su 0 sh -c 'cat /sys/class/power_supply/battery/capacity'"
```

> [!TIP]
> If `su -c` is not supported by your root implementation, fall back to `su 0 sh -c '...'`.

---

## Conventions

### Units

| Suffix / field | Unit | Example |
|---|---|---|
| `*_now` (voltage) | microvolts (µV) | `4455000` = 4.455 V |
| `batt_inbat_voltage*`, `wc_v*`, `fg_full_voltage` | millivolts (mV) | `4455` = 4.455 V |
| `current_now`, `current_avg` | milliamps (mA) | `46` = 46 mA |
| `batt_current_ua_*` | microamps (µA) | `47000` = 47 mA |
| `power_now` | microwatts (µW) | `1668750` = 1.67 W |
| `temp`, `batt_temp`, `blk_temp` | 0.1 °C | `383` = 38.3 °C |
| `capacity`, `fg_asoc` | percent (%) | `100` |
| `charge_counter` | microamp-hours (µAh) | `284000` = 284 mAh |
| `time_to_full_now`, `safety_timer_info` | seconds / milliseconds | `2391` s |
| `batt_temp_adc`, `blk_temp_adc`, `batt_vol_adc` | raw ADC counts | `1367` |

### Access legend

| Flag | Meaning |
|---|---|
| `R` | Read-only |
| `R/W` | Writable |
| `W` | Write-only / trigger |
| `R/W*` | Writable only if the build enables it (`CONFIG_ENG_BATTERY_CONCEPT`, `CONFIG_SEC_FACTORY`, etc.); otherwise the write may silently fail with `-EINVAL` |
| `—` | Not applicable |

---

## Node Layout

```
/sys/class/power_supply/
├── ac                  # wired mains (not connected here)
├── usb                 # USB (not connected here)
├── wireless            # wireless charger, logical supply
├── wpc                 # wireless power receiver chip (WPC)
├── s2mpw05-charger     # PMIC charger
├── s2mpw05-fuelgauge   # fuel gauge
└── battery             # aggregated battery node (main reference below)
```

---

## battery Node Reference

All paths below are relative to `/sys/class/power_supply/battery/`.

### Standard `power_supply` Fields

These follow the generic Linux `power_supply` ABI and are read-only.

| Node | Access | Unit | Description | Example |
|---|---|---|---|---|
| `type` | R | string | Supply type | `Battery` |
| `present` | R | bool | Battery physically present | `1` |
| `status` | R | enum | `Charging` / `Discharging` / `Full` / `Not charging` | `Full` |
| `charge_type` | R | enum | Charging mode (`Fast`, `Normal`, …) | `Fast` |
| `health` | R | enum | `Good` / `Overheat` / `Dead` / … | `Good` |
| `online` | R | int | Active source id (wireless here) | `18` |
| `technology` | R | string | Chemistry | `Li-ion` |
| `capacity` | R | % | State of charge shown in the UI | `100` |
| `voltage_now` | R | µV | Present battery voltage | `4455000` |
| `voltage_avg` | R | µV | Average voltage | `4455000` |
| `current_now` | R | mA | Present current | `46` |
| `current_avg` | R | mA | Average current | `46` |
| `power_now` | R | µW | Input/charge power | `1668750` |
| `charge_counter` | R | µAh | Remaining charge | `284000` |
| `charge_now` | R | raw | Driver raw charge counter | `2` |
| `charge_control_limit_max` | R | µA | Maximum input current limit | `2670000` |
| `time_to_full_now` | R | s | Predicted time to full (meaningless when `Full`) | `2391` |
| `temp` | R | 0.1 °C | Battery temperature | `383` |
| `temp_ambient` | R | 0.1 °C | Ambient / raw FG temperature | `383` |
| `uevent` | R | text | All of the above as a key/value dump | — |

### Samsung Voltage / Current / Temperature Diagnostics

Driver-specific telemetry. Useful for debugging charging behaviour.

| Node | Access | Unit | Description | Example |
|---|---|---|---|---|
| `batt_inbat_voltage` | R | mV | Battery terminal voltage | `4455` |
| `batt_inbat_voltage_ocv` | R | mV | Open-circuit voltage (OCV) | `4455` |
| `batt_vfocv` | R | mV | OCV reported by the fuel gauge | `4455` |
| `batt_vol_adc` | R | raw | Raw voltage ADC (unused) | `0` |
| `batt_temp` | R/W* | 0.1 °C | Battery temperature (writable only in ENG/FACTORY builds) | `381` |
| `batt_temp_adc` | R | raw | Raw NTC/ADC code | `1367` |
| `blk_temp` | R | 0.1 °C | "Blanket"/case temperature | `407` |
| `blk_temp_adc` | R | raw | Raw ADC code for case temperature | `1287` |
| `chg_current_adc` | R | raw | Charger current ADC (unused) | `0` |
| `batt_current_ua_now` | R | µA | Instantaneous current | `47000` |
| `batt_current_ua_avg` | R | µA | Average current | `49000` |
| `batt_current_event` | R | bitmask | Current event flags (overheat, SIOP, OVP, …) | `0` |
| `batt_misc_event` | R | bitmask | Misc event flags | `4096` (`0x1000` = wireless auth pass) |
| `batt_chip_id` | R | int | Charger chip id (`0` = not reported) | `0` |
| `batt_type` | R/W* | string | Battery model string (cosmetic; restored from DT on boot) | `GH43-05157A+AA1Y411uS+XXXXXXX` |

### Power Source & Wireless Charging

| Node | Access | Unit | Description | Example |
|---|---|---|---|---|
| `batt_charging_source` | R | int | Active cable/source type. On this Wear build `18` = authenticated 5 W wireless (`Cable(AUTH_WRL_5W 90)` in `dmesg`). **Phone kernels use a different enum** (18 = QC30). | `18` |
| `batt_inbat_wireless_cs100` | R | int | Wireless charger (CS100) status, `1` = active | `1` |
| `wc_status` | R | int | Charging is currently over the wireless path | `1` |
| `wc_enable` | R/W | bool | Enable the wireless receiver | `1` |
| `wc_control` | R/W | bool | Software control of WPC (sends `WC_CONTROL`/`WPC_EN` to the chip) | `1` |
| `wc_control_cnt` | R/W | int | Number of `wc_control` toggles | `3` |
| `wc_vout` | R | mV | Receiver output voltage | `4730` |
| `wc_vrect` | R | mV | Rectified voltage | `4780` |
| `wc_op_freq` | R | 0.1 kHz | Operating frequency (`1462` = ~146.2 kHz, Qi) | `1462` |
| `wc_op_freq_strength` | R | % | Signal quality/strength | `100` |
| `wc_tx_id` | R | int | Transmitter (pad) id | `91` |
| `wc_tx_mfc_iin_from_uno` | R | mA | Input current reported by the transmitter | `161` |
| `wc_cmd_info` | R | hex | Last TX command/value | `0x00 0x00` |
| `wc_auth_adt_sent` | R | enum | Auth state: `None` / `Start` / `Sent` / `Received` / `Fail` / `Pass` | `Pass` |
| `batt_wireless_firmware_update` | R/W* | bool | Receiver firmware-update mode | `0` |
| `otp_firmware_result` | R | int | OTP firmware check result | `-1` |
| `otp_firmware_ver` / `otp_firmware_bin` | R | int | Wireless chip firmware version | `20005` |

### Fuel Gauge, SOC, Capacity & Cycles

| Node | Access | Unit | Description | Example |
|---|---|---|---|---|
| `fg_asoc` | R/W | % | "Absolute" SOC from the fuel gauge; writable to override | `100` |
| `fg_capacity` | R | hex quartet | `designed absolute temporary current`; `0x011c` = 284 mAh | `0x011c 0 0 0` |
| `batt_capacity_max` | R | raw | FG `ENERGY_FULL_DESIGN` in raw FG units (not mAh) | `990` |
| `cisd_fullcaprep_max` | R | mAh | Full capacity with wear accounted for | `284` |
| `batt_read_raw_soc` | R | raw | Raw FG SOC (scale is FG-specific) | `5812` |
| `fg_cycle` | R | int | Cycle count from the fuel gauge (unsupported here) | `0` |
| `battery_cycle` | R/W | int | Cycle count from CISD/driver (see [Cycle Count](#deep-dive-cycle-count)) | `125` |
| `fg_fullcapnom` | R | int | Nominal full capacity (unsupported) | `0` |
| `fg_full_voltage` | R | mV | `float voltage restart threshold` | `4450 4350` |
| `batt_reset_soc` | W | trigger | Reset FG SOC, but only when a JIG is detected | — |

### Charge Termination, Timers & Voters

| Node | Access | Unit | Description | Example |
|---|---|---|---|---|
| `safety_timer_set` | R/W | bool | Safety charge timer enabled | `1` |
| `safety_timer_info` | R | ms | Safety timer counter (~2.1 h) | `7620515` |
| `set_stability_test` | R/W* | bool | Stability-test flag | `0` |
| `tct_low_current_mode` | R/W* | bool | Low-current test mode | `0` |
| `voter_status` | R | text | Per-subsystem vote results (`TOPOFF`, `CHGEN`, `FV`) deciding charge enable/termination/float voltage | — |
| `battery_dump` | R | CSV | Service dump: `Vbat, Ibat, Imax, Ichg, temp, status, mode, health, cable, SIOP, thermal zone, safety time, cycle, …` | — |

### Modes & Controls (writable)

This is the section that actually changes behaviour. Treat each write as a hardware action.

| Node | Access | Values | Description |
|---|---|---|---|
| `wc_enable` | R/W | `0`/`1` | Disable/enable the wireless receiver |
| `wc_control` | R/W | `0`/`1` | Same, but also commands the chip (harder toggle) |
| `wc_control_cnt` | R/W | int | Toggle counter |
| `batt_slate_mode` | R/W | `0` normal, `1` slate (charging/BUCK off), `2` smart slate | The cleanest kernel-level "stop charging" switch |
| `store_mode` | R/W | `0`/`1` | Retail/store mode: limits charge for display units |
| `factory_mode` | R/W | `0`/`1` | Factory charging logic (see [Factory Mode](#deep-dive-factory-mode)) |
| `factory_mode_bypass` | R/W* | `0`/`1` | Bypass charger authentication (`POWER_SUPPLY_PROP_AUTHENTIC`); may be a no-op on retail Wear |
| `test_mode` | R/W* | int | Test mode selector |
| `siop_level` | R/W | `0..100` | Current-limit level (`100` = full current, lower = slower/cooler) |
| `safety_timer_set` | R/W | `0`/`1` | Disable/enable the safety timer |
| `batt_wdt_control` | R/W | `0`/`1` | `1` stops kicking the charger watchdog (diagnostics) |
| `batt_swelling_control` | R/W | `0`/`1` | Swelling/thermal skip flag (semantics can differ per build) |
| `batt_misc_test` | R/W* | `0` reset, `1` display test | `1` enables store mode + disables thermal checks |
| `batt_shipmode_test` | R/W | `0`/`1` | Ship mode: disconnects the battery, device powers off (see [Ship Mode](#deep-dive-ship-mode)) |
| `batt_reset_soc` | W | any | Reset FG SOC; only acts when a JIG is detected |
| `fg_asoc` | R/W | `0..100` | Override ASOC (used for health/aging) |
| `batt_type` | W* | string | Overwrite the battery model string (cosmetic) |
| `batt_filter_cfg` | W* | config | FG digital filter configuration |
| `batt_temp` | W* | `0`/`1` | ENG/FACTORY only: toggle `skip_swelling` |
| `event` | W* | bitmask | Inject `BATT_EVENT_*` bits (LCD/call/…); mostly disabled on Watch |
| `update` | W* | any | Trigger a battery-data refresh (if compiled in) |

### CISD / History / Service

CISD is Samsung's battery-statistics block persisted in the PMIC/FG.

| Node | Description |
|---|---|
| `cisd_data` | Raw statistics array |
| `cisd_data_json` | Human-readable statistics (see below) |
| `cisd_data_d_json` | Daily statistics |
| `cisd_wire_count` | Number of wired connections |
| `cisd_wc_data` / `cisd_wc_data_json` | Per-pad wireless statistics |
| `prev_battery_data` / `prev_battery_info` | Last saved `V/T/jig/chg` tuple |

Example `cisd_data_json`:

```json
{
  "FULL_CNT": 334,
  "RECHARGING_CNT": 57,
  "BATT_CYCLE": 125,
  "WIRE_CNT": 8,
  "WIRELESS_CNT": 902,
  "HIGH_SWELLING_CNT": 105,
  "BATT_THM_MAX": 611,
  "BATT_THM_MIN": 56
}
```

`BATT_THM_MAX`/`MIN` are 0.1 °C (61.1 °C / 5.6 °C). Example daily block:

```json
{
  "FULL_CNT_D": 1,
  "WIRELESS_CNT_D": 2,
  "BATT_THM_MAX_D": 417,
  "BATT_THM_MIN_D": 184
}
```

> [!NOTE]
> The following nodes are **phone event placeholders** and are empty/unused on the Watch: `fota_download`, `wibro`, `wifi`, `lte`, `gps`, `lcd`, `call`, `2g_call`, `3g_call`, `talk_gsm`, `talk_wcdma`, `data_call`, `music`, `video`, `browser`, `hotspot`, `camera`, `camcorder`.

### Read-only Fields (writes ignored)

`batt_charging_source`, `batt_capacity_max`, `capacity`, `status`, `health`, `charge_counter`, `charge_control_limit_max`, `batt_read_raw_soc`, `batt_lp_charging`, all `fg_*` except `fg_asoc`, `wc_status`, `batt_chip_id`, `batt_inbat_*`, `voter_status`.

---

## Other `power_supply` Devices

| Device | Fields | Description |
|---|---|---|
| `ac` | `online=0`, `type=Mains` | Wired mains; not connected |
| `usb` | `online=0`, `type=USB` | USB; not connected |
| `wireless` | `online=1`, `present=1`, `type=Wireless` | Wireless charging active |
| `wpc` | `online=18`, `ibuck=154`, `fw=0x20005`, `addr`, `data`, `size`, `watchdog_test=0` | Wireless receiver chip: buck current, firmware, I²C access |
| `s2mpw05-charger` | `online=1` | PMIC charger online |
| `s2mpw05-fuelgauge` | `online=0` | Fuel gauge (`online` here does not indicate operation) |

---

## Deep Dive: Cycle Count

On the tested watch the count is **125**.

| Source | Value |
|---|---|
| `battery_cycle` (sysfs) | `125` |
| `cisd_data_json` → `BATT_CYCLE` | `125` |
| Framework `dumpsys battery` → `mSavedBatteryUsage` | `12563` (≈ 125.63) |
| `fg_cycle` | `0` (fuel gauge does not count cycles) |

**How it works.** The kernel does not increment the counter. `battery_cycle` is a sink: a write sets `battery->batt_cycle` and `cisd.data[CISD_DATA_CYCLE]`. Userspace (Samsung `BatteryService` / SDHMS) computes and writes the value. The stored `batt_cycle` then feeds aging / step-charging decisions (`sec_bat_aging_check`, thresholds from `age_data[].cycle`).

```bash
adb shell "su -c 'cat /sys/class/power_supply/battery/battery_cycle'"
adb shell "su -c 'echo 0 > /sys/class/power_supply/battery/battery_cycle'"
```

> [!IMPORTANT]
> A direct sysfs write is **temporary**. After a reboot the framework rewrites the value from its own persisted `mSavedBatteryUsage`. To reset it permanently you must also clear the framework/SDHMS battery data, not just the sysfs node.

---

## Deep Dive: Ship Mode

Ship mode physically **opens the battery FET**, disconnecting the cell from the board so the device does not self-discharge in storage or transit. The watch turns off and **will not boot on the power button** — it wakes only when a charger (VBUS) is connected.

**Control chain:**

1. Write `1` to `batt_shipmode_test`.
2. `sec-battery` forwards `POWER_SUPPLY_EXT_PROP_SHIPMODE_TEST = 1` to the charger supply.
3. The charger driver (`s2mpw05-charger`) sets the ship-mode bit in the PMIC. Samsung charger drivers implement this as a single register bit (e.g. `max77705` uses `CHG_CNFG_07` SHIPMODE). The exact `s2mpw05` register is not public.
4. Writing `0` clears the bit.

**Automatic ship mode** is temperature driven (`POWER_SUPPLY_EXT_PROP_AUTO_SHIPMODE_CONTROL`) inside `sec_bat_get_temperature_info`:

| Condition | Value written | Effect |
|---|---|---|
| `temp < 0 °C` | `0` | Auto ship mode enabled (`shipmode_en = true`) |
| `temp >= 50 °C` | `1` | Auto ship mode disabled |

It can be disabled entirely via the device-tree flag `dis_auto_shipmode_temp_ctrl`.

> [!CAUTION]
> `echo 1 > batt_shipmode_test` powers the watch off and removes it from ADB. It comes back only when placed on a charger.

---

## Deep Dive: Factory Mode

Factory mode makes the driver trust the hardware during production testing.

**Sources:**
- Module parameter `factory_mode` (boot cmdline `sb-ext.factory_mode=1`).
- Sysfs `factory_mode` → `battery->factory_mode`.
- JIG detection (`is_jig_on`) has the same effect.

**What it changes** (`sec_battery.c`):

| Check | Behaviour in factory mode |
|---|---|
| `sec_bat_check` | Skips battery presence/validity check |
| `sec_bat_ovp_uvlo_check` | Skips OVP/UVLO voltage protection |
| `sec_bat_check_store_mode` | Store mode is bypassed |
| CISD checks | Skipped |

Related nodes:

- `factory_mode_bypass` → charger `POWER_SUPPLY_PROP_AUTHENTIC` (bypass accessory authentication).
- **Not present on the Watch** (phone-only): `factory_mode_relieve` (→ input voltage regulation), `normal_mode_bypass` (→ current measurement), `factory_voltage_regulation` (→ factory voltage regulation + FG capacity reset).

```bash
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/factory_mode'"
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/factory_mode_bypass'"
```

---

## Deep Dive: Store Mode

Store mode is separate from factory mode. It limits input power through the `VOTER_STORE_MODE` voter and `store_mode_max_input_power`, and once `capacity >= store_mode_charging_max` it stops charging (`CHARGING_OFF` / `BUCK_OFF`). It is used for retail display units. Enabling factory mode disables store mode.

```bash
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/store_mode'"
```

---

## Practical Recipes

### Read a field

```bash
adb shell "su -c 'cat /sys/class/power_supply/battery/capacity'"
```

### Write a field (root)

```bash
adb shell "su -c 'echo 0 > /sys/class/power_supply/battery/wc_enable'"
```

### Stop charging without removing the watch from the pad

```bash
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/batt_slate_mode'"
adb shell "su -c 'echo 0 > /sys/class/power_supply/battery/batt_slate_mode'"
```

### Disable / re-enable wireless charging

```bash
adb shell "su -c 'echo 0 > /sys/class/power_supply/battery/wc_enable'"
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/wc_enable'"
```

### Slow down / cool down charging

```bash
adb shell "su -c 'echo 50 > /sys/class/power_supply/battery/siop_level'"
```

### Reset the safety timer

```bash
adb shell "su -c 'echo 0 > /sys/class/power_supply/battery/safety_timer_set'"
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/safety_timer_set'"
```

### Reset SOC (only works with a JIG attached)

```bash
adb shell "su -c 'echo 1 > /sys/class/power_supply/battery/batt_reset_soc'"
```

### Dump every readable field

```bash
adb shell 'su -c "for f in /sys/class/power_supply/battery/*; do \
  if [ -f \$f ]; then echo ===\$(basename \$f)===; cat \$f; fi; done"'
```

---

## Monitoring

The `sec-battery` driver logs charging decisions to the kernel ring buffer:

```bash
adb shell "su -c 'dmesg -w | grep sec_bat'"
```

Look for lines such as `Cable(AUTH_WRL_5W 90)`, `Ichg`, `Imax`, `SOC`, and `Tbat`. The `battery_dump` node also emits a CSV snapshot suitable for periodic logging.

---

## Safety and Persistence

- `batt_shipmode_test` powers the device off and disconnects the battery; only a charger revives it.
- `batt_slate_mode`, `siop_level`, `safety_timer_set`, and `batt_wdt_control` directly affect real charging and heat. Change one at a time and watch `dmesg`.
- `batt_swelling_control` and `batt_misc_test` can disable thermal protections. Do not leave them set.
- Several writes are build-gated (`CONFIG_ENG_BATTERY_CONCEPT`, `CONFIG_SEC_FACTORY`) and may be silently ignored (`-EINVAL`) on retail firmware.
- `power_supply` sysfs is **not a stable ABI**; all changes reset on reboot.

> [!CAUTION]
> Repeatedly disabling thermal or safety protections can permanently damage the battery or the device. Never ship or store a watch in a modified charging state.

---

## How This Was Derived

- Live inspection of `/sys/class/power_supply/*` on a rooted SM-L310 (`fresh7bl`).
- Samsung `sec-battery` driver sources (`sec_battery.c`, `sec_battery_sysfs.c`, `sec_cisd.c`) from the public `android_kernel_samsung_o1s` LineageOS 20 mirror, used to confirm the write paths, CISD semantics, ship-mode/factory-mode logic, and the charger `power_supply` extended properties.
- Cross-checked against Samsung charger drivers (e.g. `max77705_charger.c`) for the `POWER_SUPPLY_EXT_PROP_SHIPMODE_TEST` / `AUTO_SHIPMODE_CONTROL` register behaviour.

Because `s2mpw05-charger` is not in mainline and its register map is not public, PMIC-level register names are inferred from the driver behaviour, not confirmed.

---

## Contributing

Corrections and additional device reports are welcome. When opening an issue or PR, include:

- Device model and codename
- Kernel version (`uname -a`)
- `getprop ro.build.display.id`
- The relevant `cisd_data_json` and `dumpsys battery` output
