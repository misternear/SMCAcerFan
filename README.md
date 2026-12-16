# SMCAcerFan

macOS VirtualSMC sensor and fan-control kext for the **Acer Aspire E5-575** (direct Embedded Controller port I/O over `0x62`/`0x66`, exposing standard Apple SMC fan keys for CLI control).

> [!WARNING]
> **AI-Generated ("Vibecoded") Kernel Extension:** This driver was completely vibecoded with an AI assistant rather than written by an experienced macOS kernel developer. Because it runs in kernel space and performs raw port I/O directly against the Embedded Controller (`0x62`/`0x66`), bugs or running it on an incompatible laptop may cause EC lockups, kernel panics, or improper thermal/fan behavior—use at your own risk and keep a working backup EFI/bootable recovery USB handy.

**Confirmed Working Environment:** macOS **15.8.3** (Build `24H241`, `x86_64`) on an Acer Aspire E5-575 (Intel Skylake, IT8987 EC); also previously confirmed on macOS **15.7.5** (Build `24G624`). Other macOS versions and Acer models have not been tested.

---

## Overview & How It Works

Acer Aspire E5-575 laptops manage fan speed through an Embedded Controller (EC) register map rather than standard ACPI fan methods or Super I/O fan PWM registers.

`SMCAcerFan.kext` bridges this EC interface to macOS's VirtualSMC ecosystem:

1. **EC Sanity Probe (`AcerFanController::probe`):** Reads EC registers `0x93` (fan mode) and `0x55` (fan level) over ports `0x62`/`0x66`. If `0x93` is not a recognized state (`0x00`, `0x04`, or `0x14`) or `0x55 > 8`, the kext aborts cleanly without writing to the EC.
2. **VirtualSMC Key Registration:** Registers 8 standard fan keys (`FNum`, `F0ID`, `F0Ac`, `F0Mn`, `F0Mx`, `F0Tg`, `F0Md`, and `FS! `) as soon as VirtualSMC publishes itself. There is **no** deferred registration delay in the code (`SubmitDelayMS` and `submitTimer` in `SMCAcerFan.hpp` are unused).
3. **500 ms Watchdog Keep-Alive (`AcerFanController::tick`):** When manual mode is active (`F0Md = 1`, `FS! ` bit 0 = 1, **or `F0Mn` has been set to a nonzero RPM**), the workloop timer checks `0x93`, writes `0x14` if it is not already there, and writes the quantized target level (`0–8`) to `0x55` every `500 ms` so the Acer EC watchdog does not revert to BIOS automatic control.
4. **90 °C CPU Thermal Failsafe:** Reads Intel CPU TjMax once at probe (`0x1A2`) and the digital thermal readout (`0x1B1` package, falling back to `0x19C` core) on every tick. If CPU temperature reaches **90 °C**, `SMCAcerFan` overrides manual mode and returns fan control to the BIOS (`0x93 = 0x04`, `0x55 = 0`) until the CPU cools to **≤ 80 °C**, after which manual mode resumes if still requested. (Logic verified in source; the failsafe was not triggered by heating the CPU during testing.)
5. **Lifecycle & Failure Handling:** Hands fan control back to the BIOS on system sleep, shutdown, or restart. After 5 consecutive EC I/O failures it marks the EC unusable and stops touching it (it does **not** explicitly write `0x93 = 0x04` / `0x55 = 0`). Unloading is intentionally unsupported: `stop()` calls `PANIC` and `terminate()` refuses, so there is no graceful `restoreAuto()` on unload.

---

## Hardware Specificity & EC Register Map

EC register layouts are **strictly board- and firmware-specific**. Running `SMCAcerFan` on a different Acer model with a different EC firmware map may write to unrelated EC registers.

Verified register map on the **Acer Aspire E5-575**:

| EC Register | Name | Values | Description |
| :--- | :--- | :--- | :--- |
| `0x93` | Fan Mode | `0x00` / `0x04` = Auto<br>`0x14` = Manual | `0x00` is cold-boot BIOS default; `0x04` restores BIOS automatic control; `0x14` enables manual override. |
| `0x55` | Fan Level | `0` – `8` | Discrete speed steps (`0` = fan off / `0 RPM`, `8` = max speed / `4500 RPM`, `562.5 RPM` per step). |

---

## Exposed VirtualSMC Keys

`SMCAcerFan` publishes a single fan (`FNum = 1`). Writes to read-only keys are rejected by VirtualSMC with result `0x86`.

| Key | Type | Access | Description |
| :--- | :--- | :--- | :--- |
| `FNum` | `ui8` | Read | Number of fans (`1`). |
| `F0ID` | `{fds` | Read | Fan identifier string (`"CPU Fan"`). |
| `F0Ac` | `fpe2` | Read | Cached actual RPM from EC level `0x55` (`level × 4500 / 8`). Refreshed every tick in Manual, but only every 4th tick (2 s) in Auto, so it can stay stale for up to ~2 s after switching from Manual to Auto. |
| `F0Mn` | `fpe2` | Read / Write | Minimum RPM floor (`0` default). **Writing a nonzero value also forces manual mode**; `F0Md 00` alone will not return to BIOS Auto until `F0Mn` is reset to `00 00`. |
| `F0Mx` | `fpe2` | Read | Maximum RPM (`4500`, constant). |
| `F0Tg` | `fpe2` | Read / Write | Target RPM (`0–4500`, values above `4500` are clamped), quantized to a discrete EC level. While in Auto it reads back `0` (unless `F0Mn` > 0); a value written in Auto is stored and applied once manual mode is enabled, but is cleared by writing `F0Md 00`. |
| `F0Md` | `ui8` | Read / Write | Fan control mode (`0` = BIOS Auto, `1` = Manual). Writing `0` also clears the stored target. Reads `1` whenever manual mode is active, including when forced by `F0Mn > 0`. |
| `FS! ` | `ui16` | Read / Write | Force-manual bitmask, big-endian (`0x0001` = Manual, `0x0000` = Auto). Reads `0x0001` whenever manual mode is active, including when forced by `F0Mn > 0`. |

---

## Requirements

- **Tested OS:** macOS 15.8.3 (Build `24H241`, `x86_64`); also confirmed on macOS 15.7.5 (Build `24G624`)
- **Build Dependencies:**
  - Xcode Command Line Tools (`clang++`, `xcrun`, `make`)
  - [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK)
  - [Lilu](https://github.com/acidanthera/Lilu)
  - [VirtualSMC](https://github.com/acidanthera/VirtualSMC)
- **Runtime Dependencies:**
  - [Lilu.kext](https://github.com/acidanthera/Lilu)
  - [VirtualSMC.kext](https://github.com/acidanthera/VirtualSMC)

---

## Building from Source

1. Clone the SDK dependencies into `deps/`:
   ```sh
   mkdir -p deps
   git clone https://github.com/acidanthera/MacKernelSDK.git deps/MacKernelSDK
   git clone https://github.com/acidanthera/Lilu.git deps/Lilu
   git clone https://github.com/acidanthera/VirtualSMC.git deps/VirtualSMC
   ```
   This was built and tested against MacKernelSDK `3f75008`, Lilu `05001c3`, and VirtualSMC `ebea726` (x86_64, macOS 15.8.3, Command Line Tools only). The commands above clone the current default branches; if a later upstream change breaks the build, check out those commits inside `deps/`.
2. Compile `SMCAcerFan.kext` and the `smctest` CLI utility:
   ```sh
   make
   clang -O2 -Wall -framework IOKit -framework CoreFoundation tools/smctest.c -o tools/smctest
   ```
   The compiled kext is written to `build/SMCAcerFan.kext`.

---

## Installation (OpenCore)

1. **Copy Kext:**
   Place `build/SMCAcerFan.kext` into `EFI/OC/Kexts/` on your EFI partition.
2. **Register in `EFI/OC/config.plist` (`Kernel -> Add`):**
   Ensure `Lilu.kext` and `VirtualSMC.kext` load **before** `SMCAcerFan.kext`.
3. **Install `smctest` CLI Helper:**
   Build the current source first, then install it:
   ```sh
   clang -O2 -Wall -framework IOKit -framework CoreFoundation tools/smctest.c -o tools/smctest
   sudo install -m 755 tools/smctest /usr/local/bin/smctest
   ```
   Older builds of `smctest` do not detect `kIOReturnNotPrivileged` on writes and exit `0` even though nothing was written. The current `tools/smctest` prints `write failed (not privileged - run with sudo)` and exits `1`. Reinstall if you have an older binary.
4. **Reboot macOS.**

---

## Verification & Diagnostics

- **Check IOReg Diagnostic Log:**
  ```sh
  ioreg -l -w0 | grep "SMCAcerFan-Log"
  ```
  `probe: EC ok` and `plugin submitted OK` appear right after the kext loads, followed by periodic `alive tick=...` lines (one every 60 s). The log is an 1800-byte ring buffer, so once the machine has been up a while only the newest `alive tick=... usable=1 manual=0 failsafe=0` lines remain (the probe/submission lines are evicted after roughly 15 minutes).
- **Read Live SMC Fan Keys:**
  ```sh
  smctest read
  ```
  Confirm `FNum -> 1`, `F0Mx -> 4500 rpm`, and `F0Ac` tracks live fan RPM. Reads work without sudo; writes require `sudo`.

---

## CLI Usage

`fpe2` values are encoded as big-endian unsigned 16-bit integers equal to `RPM × 4`:

| Target Speed | EC Level | `fpe2` Hex Bytes | Command |
| :--- | :--- | :--- | :--- |
| **0 RPM (Off)** | `0` | `00 00` | `sudo smctest write F0Tg 00 00 && sudo smctest write F0Md 01` |
| **1125 RPM (25%)** | `2` | `11 94` | `sudo smctest write F0Md 01 && sudo smctest write F0Tg 11 94` |
| **2250 RPM (50%)** | `4` | `23 28` | `sudo smctest write F0Md 01 && sudo smctest write F0Tg 23 28` |
| **3375 RPM (75%)** | `6` | `34 BC` | `sudo smctest write F0Md 01 && sudo smctest write F0Tg 34 BC` |
| **4500 RPM (100%)** | `8` | `46 50` | `sudo smctest write F0Md 01 && sudo smctest write F0Tg 46 50` |
| **BIOS Auto** | Auto | `00 00` | `sudo smctest write F0Tg 00 00 && sudo smctest write F0Md 00` |

All five speed rows and the BIOS Auto reset were verified on the E5-575. Notes:

- Write `F0Md 01` **before** `F0Tg` (as shown). Writing `F0Tg` while in Auto is accepted and stored, but reads back `00 00` and does not start the fan until manual mode is enabled.
- `F0Mn` is `0` by default and the kext never writes it, so the BIOS Auto row above works as-is. If `F0Mn` is nonzero, clear it first with `sudo smctest write F0Mn 00 00` (see Quirks #3).

---

## Known Bugs, Limitations & Quirks

### 1. Coarse 9-Step RPM Granularity
- **Cause:** The Acer E5-575 EC register `0x55` only accepts integer levels `0` through `8` (`562.5 RPM` per step). `F0Tg` writes are rounded to discrete EC steps (`0`, `562`, `1125`, `1687`, `2250`, `2812`, `3375`, `3937`, or `4500` nominal RPM), and values above `4500` clamp to `4500`.
- **Not strictly "nearest":** any nonzero RPM below roughly `282` is forced up to level 1 instead of rounding to `0`; for example, writing `100 RPM` (`01 90`) reads back as `562 RPM` (`08 C8`).

### 2. No Tachometer Feedback in Auto Mode
- **Cause:** EC register `0x55` reflects the EC's commanded level rather than a raw hall-effect pulse counter, so `F0Ac` reports the quantized step RPM (`level × 4500 / 8`).
- **Refresh lag:** In Auto the kext only polls `0x55` every 4th tick (2 s), so after switching from Manual to Auto, `F0Ac` can keep reporting the old manual RPM for up to ~2 s.

### 3. `F0Mn` Silently Forces Manual Mode
- **Cause:** `AcerFanController::manual()` returns true when either `wantManual` is set or `minLevel > 0`.
- **Effect:** Writing a nonzero `F0Mn` starts manual control even without `F0Md 01` / `FS! 00 01`, and `F0Md 00` alone cannot return to BIOS Auto while `F0Mn > 0`. Reset `F0Mn` to `00 00` first. The same floor also makes `F0Tg`, `F0Md`, and `FS! ` reflect the manual/floor state.
- **Default:** `F0Mn` is `0`; this only happens after a nonzero `F0Mn` write.

### 4. Stored Target Is Hidden in Auto Mode
- **Cause:** `F0Tg` reads back the effective level, which ignores the stored `targetLevel` while `wantManual` is false.
- **Effect:** A target written in Auto reads back as `0` until manual mode is enabled; `F0Md 00` also clears the stored target.

### 5. Unload and EC-Failure Handling
- **Unload:** `SMCAcerFan::stop` calls `PANIC` and `terminate` refuses, so the kext cannot be gracefully unloaded and does not call `restoreAuto()` on unload. Kext injection mistakes can therefore panic the machine—keep a recovery EFI.
- **EC failures:** Five consecutive EC I/O failures only set `usable = 0` and stop further EC access; they do not write the BIOS Auto state (`0x93 = 0x04`, `0x55 = 0`).
