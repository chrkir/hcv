```markdown
# Changelog – embdes HCV Firmware & Hardware

All notable changes to the **embdes HCV** firmware, DID profiles, and hardware revisions are documented in this file.
---

## V1.75 - 2026-12-23

### Added
- Error detection and logging for the VX3 task (TWAI transmit errors, bus-off states, and mutex timeouts) to simplify bus and hardware conflict diagnostics on Connector 91.
- Automatic configuration header / startup snapshot in `/error.log` (firmware version and current configuration state).
- Dynamic log buffer allocation with automatic recovery on buffer overflow.

### Changed
- Reworked VX3 polling on Connector 91 with timeout handling, circuit-breaker logic (temporarily blocking unresponsive DIDs instead of redundant polling), and improved coexistence with external master traffic (passive listening / opportunistic gap polling).

### Fixed
- Memory alignment handling for configuration data (removed `packed` attribute / aligned 32-bit fields and safe `memcpy` access helpers) to prevent memory access crashes.
- Web handler buffer initialization and explicit type conversions to prevent null-pointer issues and stack overflows when processing configuration and log data.

### Update Notes
- If you are updating from a version prior to 1.70, this release also includes cumulative improvements such as unified Home Assistant auto-discovery, E3 multi-frame decoding fixes, improved MQTT settings persistence across updates, and Vitocal 200 (`v200`) support.
- If an issue persists after updating to 1.75, please attach `/error.log` when opening an issue — the new startup header and VX3 diagnostics significantly speed up troubleshooting.

---

## V1.70 (2026-12-16)

- **Vitocal 200:** Added Vitocal 200 firmware load support
- **Vitocharge VX3:** Expanded VX3 message handling/decoding and optimized VX3 polling task (boot delay, master detection, error logging)
- **Bus Check (X91):** Added validation check for invalid passive configuration on connector X91
- **Data Model:** Added code support to allow extending Configuration data in file system
- **E3 Multi-Frame Decoding:** Fixed `0xB0` multi-frame offset (`bytePos <= 3`) and `0xB6` handling (fixes `+25.6` jumps on DID 548)
- **Home Assistant & Data Types:** Unified HA Auto-Discovery onto central type table (`haTypeTable`) and added `FLOAT_PKWH_10`
- **Generic Types:** Added `FLOAT_10`, `FLOAT_KELVIN_10`, and `COUNTER_INC` (`vcalobj`: DID 526, 528, 1770, 2369, 2569)
- **Power Calculation:** Corrected compressor power curve in the lower speed range (DID 9999)
- **MQTT Persistence:** Fixed persistence of MQTT configuration across firmware updates

---

## [v1.65] - Vitocal 200 (V200) Support, PoE CAN LED & Cumulative Fixes (v1.62–v1.65)

### v1.65
- **V200 Hardware Support:** Initial firmware support for Viessmann Vitocal 200 (`V200`) heat pump hardware.
- **PoE Hardware (`HCVe2-PoE`):** Added CAN bus activity LED indication on the PoE board revision.
- **`vcalobj.did` Definitions:** Fixed value definitions and scaling for DIDs `424`, `425–426`, `531`, and `2350–2351`.

### v1.64
- **DID Version Control:** Introduced version tracking for the `vcalobj.did` object definition file.
- **DID 548 Handling:** Fixed description and multi-value decoding for DID `548` (`EnergyConsumptionCentralHeating`).

### v1.63
- **Boot & AP Mode:** Fixed boot sequence and Access Point (`HCV_AP`) fallback handling when no Wi-Fi credentials are configured.
- **DID Fallback Cleanup:** Removed hardcoded default DIDs and replaced them with a load status message when no `.did` / `vobjects.dat` objects are present.
- **DID Write Check:** Disabled the restrictive DID write check (write permission check now always returns enabled).

### v1.62
- **Home Assistant Discovery:** Fixed invalid `state_class` attributes and integer percentage entity definitions in MQTT auto-discovery.
- **Compressor Power:** Fixed electrical/thermal compressor power calculation based on compressor RPM.

---

## [v1.60] – HCV-PoE Support & Unified Firmware

### New Features
- **HCV PoE Variant Support:** Added hardware adaptation for the Power-over-Ethernet (`HCVp`) board revision.
- **Unified Firmware (Common Build):** Single firmware binary (`HCV-*.bin`) supporting all current hardware variants (Wi-Fi, Ethernet, and Ethernet + PoE) with automatic hardware detection.
- **OTA Firmware Verification:** Added extended integrity and CRC verification for firmware binaries during over-the-air updates.

### Bug Fixes
- **Wi-Fi Reconnect & Watchdog:** Fixed Wi-Fi reconnect/reset handling and resolved an issue where the Wi-Fi watchdog (AP detection) was disabled.

---

## [v1.55] – Home Assistant Discovery & Vitocharge VX3 Improvements

### What's New in v1.55
- **Home Assistant JSON:** Fixed DID value synchronization and discovery templates (`value_json` fallback) for Home Assistant so values not transmitted in every cycle reliably retain their previous state and `LoadProhibited` crashes during discovery are prevented.

### Included Changes from v1.53 – v1.54
- **Log Conversion & Download (v1.54):** Fixed an issue when converting and downloading CAN logs.
- **Vitocharge VX3 CAN Handling (v1.54):** Enhanced CAN handling for VX3 (`DID 451`, Service `0x77`).
- **Vitocharge VX3 DIDs (v1.54):** Added support for VX3 DIDs `378`–`380`.Kv
- **Home Assistant Auto-Discovery (v1.53):** Added Home Assistant auto-discovery support for Vitocharge VX3.

### Post-Update Notes
- **Existing Home Assistant Entities:** Re-triggering Home Assistant discovery after updating to `v1.55` is recommended so the updated `value_template` definitions are applied.
- **Custom DIDs:** Continue maintaining custom or model-specific DID additions in `user.did` so they persist across firmware updates.
- **Updated Profile:** Update `vcalobj.did` to the latest release version.

---

## [v1.52] – Home Assistant Discovery & DID Control Update

### New Features
- **Electrical Compressor Power Calculation:** Added virtual sensor `CompressorElectPwr` (DE: `VerdichterElektLeistung`) for real-time estimation of the compressor's electrical power consumption based on current speed (`DID 2569`).
- **New Data Type `INTEGER_10`:** Added support for tenth-RPS values (`DID 2569` / `CompressorSpeedRps`) with direct conversion to `rpm` for the Web UI, MQTT JSON, and Home Assistant.

### Improvements & Bug Fixes
- **Home Assistant MQTT Discovery (`QoS 1` + `PUBACK`):** Discovery payloads are now published sequentially with broker acknowledgment (`PUBACK`), preventing packet loss caused by TCP queue overflows on initial connect.
- **Integer Serialization in State JSON:** Integer data points (`INTEGER` / `INTEGER_10`, including compressor speed, compressor starts, and operating states) are now properly serialized into the state topic (`viessmann/wp/state`).
- **Preserved Module Selection on `.did` Upload & Restore:** Converting an uploaded `vcalobj.did` into `/vobjects.dat` no longer resets enabled system categories in the Web UI (heating circuits, DHW, buffer, etc.). Fixed boot and configuration restore loading order.
- **CAN Bus Filter for `0x55` Padding Bytes (`INT_32`):** Unused CAN padding bytes (`0x55`) in 32-bit data points (such as `DID 2496` current thermal capacity or `DID 2369` compressor starts) are now filtered in the decoder to prevent erroneous multi-million spikes.

### Post-Update Notes
- Upload the latest `vcalobj.did` once via the Web UI after flashing so `/vobjects.dat` in flash is regenerated with `INTEGER_10`.
- Reload the MQTT device in Home Assistant if entities were previously missing or stuck on `unknown`.

---

## [v1.51] – Maintenance Update

- **Fixed:** Resolved an issue with Home Assistant Discovery at startup.

---

## [v1.50] – Stability, CAN-E3 Parser Hardening & E3onCAN DID Alignment

### Highlights & New Features
- **Compressor Electrical Power Calculation Re-enabled (`ENAB_POWER_CALC`):** Restored internal electrical power estimation (`ElektrischeLeistung`) for systems without an external energy meter, using real-time compressor speed (`DID 2569`, 1:1 RPS scaling) and outdoor temperature (`DID 274`).

### Bug Fixes & Stability Improvements
- **Eliminated `1,431,655.77 kW` Power Spikes (`DID 2496` & 32-bit Padding Filter):** Added centralized element-width (`1`, `2`, `4` bytes) bounds and CAN padding-byte filtering (`0x55`, `0xAA`, `0xFF`, `0x7F`) in `processDidData()`. Invalid padding frames sent by Vitocal 250-A units are discarded while preserving the last valid sensor reading.
- **Fixed Negative Temperature Parsing (`FLOAT_TEMP_10`):** Corrected signed 16-bit casting and `0xFFFF` handling so sub-zero temperatures (below `0 °C`, including `-0.1 °C`) are accurately decoded.

### `vcalobj.did` Configuration Updates (E3onCAN Alignment)
- **`[BASE]`:** Fixed `DID 2369` (`HeatPumpCompressorStatistical` / compressor starts) payload offset (`0` instead of `6`) and 32-bit length (`4` bytes), cleaned up `DID 2346` (`Msg-Pos = 0`), and enabled `Disp = 1` for core system sensors (`274`, `268`, `269`, `282`, `318`, `1043`, `1770`, `2346`, `2351`, `2369`, `2486`–`2488`, `2496`, `2569`).
- **`[HK1]`:** Removed non-existent E3onCAN DIDs (`530`, `532`), mapped normal room setpoint to `DID 424`, corrected `Msg-Pos = 0` on `DID 531`, and aligned `DID 526` (heating curve slope) and `DID 528` (heating curve level).
- **`[HK2]`:** Replaced invalid DIDs (`500`–`507`) with verified E3onCAN Heating Circuit 2 DIDs (`425`, `397`, `527`, `529`, `286`, `332`, `402`) with `Msg-Pos = 0`.
- **`[DHW]`:** Corrected `Msg-Pos = 0` on `DID 392`, `DID 396`, and `DID 873`; removed misplaced `DID 397` and moved `DID 402` to `[HK2]`.
- **24-Byte Energy Consumption Structs (`DID 548` & `DID 565`):** Verified `Int32` Little-Endian sub-offsets (`0` = CurrentDay, `4` = SevenDays, `8` = CurrentMonth, `12` = LastMonth, `16` = CurrentYear, `20` = LastYear; scale `0.1 kWh`).

---

## [v1.48] – Multi-Adapter Support & Memory Alignment Fixes

### New Features & Enhancements
- **Multi-HCV Support:** Introduced configurable `Device Id` (default: `HCV`) to run multiple HCV adapters concurrently on the same MQTT broker without topic or Home Assistant entity collisions.
- **Dynamic Home Assistant Discovery & Topic Mapping:** `deviceId` dynamically maps into Home Assistant Discovery payloads (`uniq_id`, `dev.ids`, entity names) and base MQTT topics.
- **Configuration Backup & Restore:** Restructured Settings into a sub-dropdown (`Optionen`, `Konfiguration sichern`, `Konfiguration laden`) to save and restore device configurations locally.

### Bug Fixes & Stability Improvements
- **Memory Alignment & CPU Panic Fix:** Resolved Xtensa LX6 hardware exception crashes caused by unaligned 32-bit access in packed structures (`enabledCategories`, IP address fields).
- **MQTT Payload Null-Termination:** Ensured proper `\0` null-termination on all incoming MQTT payloads.
- **CAN Port 91 (PV/VX3) DID Isolation:** Fixed `loadVcalObjDat()` active mask logic so selecting Port 91 isolates `CAT_PV_VX3` (`0x0040`) objects.
- **RAM Object Reset:** Added `memset` array clearing in `loadVcalObjDat()` prior to DID parsing to prevent stale DIDs from persisting in RAM.
- **CAN-ID Filter Fix (`0x690` → `0x451`):** Fixed UDS diagnostic response filtering on Plug 91 so Vitocharge VX3 positive responses on CAN ID `0x451` (to requests on `0x441`) are properly processed.

---

## [v1.41] – Smart Connector Assignment, Transparent VX3 & Ethernet Rescue Mode

### Key Features
- **Smart Connector-Driven DID Assignment:** Added dedicated CAN Connector selection (**Stecker 72** vs. **Stecker 91**) in `/options`, automatically adapting available module checkboxes in the Web UI.
- **Transparent Vitocharge VX3 / PV Integration:** Embedded VX3 DIDs natively inside `/vobjects.dat` and automatically activated `CAT_VX3` (`0x0040`) when Stecker 91 is selected.
- **Early-Boot Ethernet Rescue Mode:** Strict deterministic separation between Ethernet (`netMode = 0`) and Wi-Fi (`netMode = 1`). Unplugging the LAN cable before cold boot and re-plugging within 10 seconds enters Rescue Mode (`http://hcv.local` and Telnet port 23), bypassing custom `/uobjects.dat` files for safe recovery.

---

## [v1.38] – Wi-Fi Watchdog & LwIP Stack Stability

- **Active Wi-Fi Watchdog & Auto-Recovery:** Periodically retries connection every 15 seconds if disconnected and triggers an automatic reboot (`ESP.restart()`) after 5+ minutes of continuous disconnection.
- **Deterministic Network Mode:** Strict Ethernet vs. Wi-Fi boot behavior with LAN hot-plug support.
- **LwIP Stack Crash Prevention (`mbox` Fix):** Invoked `WiFi.mode(WIFI_STA)` at the start of `startNetwork()` before launching CAN tasks, WebServer, or MQTT sockets.
- **Flexible Wi-Fi Pre-Configuration:** Replaced static SSID dropdown with `<input>` + `<datalist>` so Wi-Fi credentials can be pre-configured even while running in Ethernet mode.

---

## [v1.33] – Remote Diagnostics & W5500 Ethernet Fixes

- **Added:** Expanded Telnet terminal commands for remote diagnostics and dedicated logging for MQTT status and Wi-Fi disconnect reason codes.
- **Improved:** Enhanced Wi-Fi compatibility with modern routers (PMF handling & disabled modem-sleep) and NTP time synchronization reliability.
- **Fixed:** Cold-boot panic (`ESP_RST_PANIC`) during W5500 Ethernet initialization with plugged cable, byte-alignment offset in IP address rendering, Telnet session lifecycle on Ethernet, and relative boot timestamps.

---

## [v1.30] – HCV Ethernet & WLAN Edition

- **New Hardware Edition:** Introduced the **HCV Ethernet Edition** with dual RJ45 LAN and Wi-Fi connectivity for basement and utility room installations.

---

## [v1.29] – WebUI & CAN ID 0x693 Fixes

- **Fixed:** Access Point (AP) mode selection, main page rendering in Google Chrome, and DID access for CAN ID `0x693` (Display Unit).
- **Added:** Password visibility toggle in the WebUI configuration panel.

---

## [Hardware 1.6]

- **Changed:** Improved CAN bus line protection circuitry.

---

## [v1.22 – v1.25] – Dynamic VX3 DID Engine & 32-Bit Decoding

- **v1.25:** Improved VX3 mode detection (`Heat Pump Only`, `Heat Pump + VX3`, `VX3 Only`) and web display logic.
- **v1.24:** Added 32-bit integer handling (`P_KWH` / `P_WATT`), Big-Endian processing, signed charge/discharge power values, and multi-frame UDS responses (e.g., `DID 535`).
- **v1.23:** Removed page refresh flicker on `httpMain`, corrected `writeFlg` write-filter logic for read-only sensors, and added VX3 UI options.
- **v1.22:** Added dedicated VX3 data handler (active & passive mode), introduced `vx3obj.did`, and corrected `vcalobj.did` mappings (`DID 534/535` → `526/528`).

---

## [v1.21] – ISO-TP Multi-Frame Support

- **Added:** ISO-TP multi-frame decoding support for long DIDs spanning multiple CAN frames.

---

## [v1.20] – Wi-Fi 6 (802.11ax) & Watchdog Stability

- **Fixed:** `WiFi.begin()` parameter passing in auto-select mode, explicit 802.11ax protocol enablement on ESP32-C6 targets (`TARG_V250_C6`) for Wi-Fi 6 routers, dual `WIFI_AP_STA` scanning in AP mode, and offloaded OTA/factory reset from `async_tcp` to prevent Task Watchdog (`TWDT`) resets.
- **Added:** SSID selection dropdown with RSSI (`dBm`) indicators and Web UI factory reset in AP mode.

---

## [v1.19] – CAN & Integer Display Fixes

- **Fixed:** CAN data display regression introduced in `v1.18` and integer DID formatting.

---

## [v1.18] – MQTT Auto-Discovery & Reconnect

- **Fixed:** Home Assistant Discovery on MQTT reconnect (including retained messages), default `--` display on cold boot prior to valid bus frames, automatic DID reload after file upload, and Wi-Fi channel reset on reconnect timeout.

---

## [v1.16 – v1.17] – System Reset & Wi-Fi Manager

- **Added:** Global system reset with clean CAN bus deinitialization (`can deinit`) and reworked Wi-Fi configuration with integrated AP selection.
