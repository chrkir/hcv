# embdes HCV – Viessmann CAN-to-MQTT Adapter

> 📄 **Documentation & Downloads:** Detailed PDF manuals, firmware binaries (`.bin`), and `.did` profiles are available at **[embdes.com](https://embdes.com/download_e.html)** ([Deutsch](https://embdes.com/download.html)) and in the `/docu` folder.  
> 📜 **Version History:** See **[CHANGELOG.md](CHANGELOG.md)** for all firmware and hardware release notes.

An isolated CAN-bus adapter to read and control local data from Viessmann heat pumps (**Vitocal 250 / E3 series** and **Vitocal 200 / WO1C series**) as well as **Vitocharge VX3** battery storage systems, streaming structured JSON via **Wi-Fi, Ethernet (LAN), or Power-over-Ethernet (PoE)** to MQTT with native **Home Assistant Auto-Discovery**.

---

## 🚀 Key Features

- **100% Local Control:** No internet dependency, no cloud latency, and no ViCare Cloud API rate limits.
- **Full Galvanic Isolation:** Protects your heat pump's main controller board against ground loops and voltage transients.
- **Flexible Connectivity (Wi-Fi, LAN & PoE):** Available in Wi-Fi, Ethernet, and Ethernet + PoE hardware revisions—all powered by a single unified firmware image (`HCV-*.bin`) with automatic hardware detection.
- **Safe Bus Operation & Write Support:** Operates in non-intrusive passive listening mode on the internal refrigerant bus (Plug 72) while supporting targeted write commands (`HCV/writeDid` & Web UI) for approved setpoints, or active UDS polling on the external system bus (Plug 91).
- **Plug & Play for Home Assistant:** Built-in MQTT Auto-Discovery automatically creates all entities (temperatures, flow rates in `L/h`, energy counters in `kWh`, power in `W`, and binary states) without manual YAML configuration.
- **Universal Smart-Home Compatibility:** Works seamlessly with Home Assistant, ioBroker, evcc, Node-RED, openHAB, and IP-Symcon.

---

## 🔀 Supported Series & Target Selection (V250 / E3 vs. V200)

This project supports both the **E3 / One Base Generation** (e.g., Vitocal 250-A, 250-S, 252-A, 150-A, plus Vitocharge VX3) and the **Vitocal 200 / WO1C CAN Protocol** (e.g., Vitocal 200-A, 200-S) via dedicated firmware builds.

| Feature / Setting | Vitocal 250 / E3 & Vitocharge VX3 | Vitocal 200 (WO1C Series) |
| :--- | :--- | :--- |
| **Firmware Target** | `HCV-*.bin` (Unified: Wi-Fi / LAN / PoE) | `HCV200-*.bin` |
| **DID Profile File** | `vcalobj.did` (includes VX3 objects) | `vcalobj200.did` |
| **DID Format** | Decimal (e.g., `274`, `548`, `2569`) | Hexadecimal (e.g., `0x0100`, `0x0371`) |
| **Log File** | `canLog250.txt` | `canLog200.txt` |
| **Bus Protocol** | E3 CAN Specification | WO1C CAN Variant |

---

## 🛠️ Project Structure & Availability

This project combines open hardware documentation with ready-to-use, pre-configured hardware units:

1. **Open Hardware (`/hardware`):** Schematics, PCB layout files, Bill of Materials (BOM), and 3D-printable enclosure STL files are available in the `/hardware` folder for DIY builds.
2. **Pre-Assembled & Ready-to-Use Hardware:** Fully assembled, tested, and pre-flashed adapters (Wi-Fi, Ethernet, and Ethernet + PoE variants) are available directly at **[embdes.com/hcv_e.html](https://embdes.com/hcv_e.html)** ([Bestellseite Deutsch](https://embdes.com/hcv_d.html)).

![Home Assistant Dashboard](images/HomeAssi-eng-2.png)  ![HCV Configuration Options](images/HCV-Setup.PNG)

---

## 💻 Getting Started

### 1. Hardware Connection
> **Safety Note:** Always disconnect your heat pump from mains power before opening the controller cover or wiring the CAN bus.

- **Plug 72 (Internal Refrigerant CAN):** Connect `CAN-H` and `CAN-L` to the adapter and select **Passive Mode (0)** in the Web UI. Ideal for high-frequency compressor, inverter, and heat pump telemetry.
- **Plug 91 (External System CAN):** Connect `CAN-H` and `CAN-L` to the adapter and select **Active Mode (1)** in the Web UI (required for Vitocharge VX3 or parallel operation alongside Vitoconnect; ensure ~60 Ω total bus termination).

### 2. Network & MQTT Setup
1. **Ethernet / PoE:** Connect a LAN cable; the adapter obtains an IP address via DHCP and is reachable at `http://hcv.local` (or its assigned IP).
2. **Wi-Fi:** On first boot (or when no network is configured), the adapter opens the `HCV-AP` hotspot at `http://192.168.3.1` to enter your Wi-Fi credentials.
3. Open **MQTT Broker Configuration** in the Web UI, enter your broker IP, port, and credentials, and enable **MQTT JSON** format for Home Assistant Auto-Discovery.

---

## 📊 Supported Data Points (Extract)

- **Analogue Sensors:** Flow/Return temperatures, Outdoor temperature, Domestic Hot Water (DHW) temperature, Compressor speed (`RPS` / `rpm`), System pressure.
- **Electrical Power Estimation:** Local real-time electrical power calculation (`ElektrischeLeistung` / `CompressorElectPwr` in `W`) without requiring an external energy meter.
- **Flow Rates:** Volumetric flow rate formatted in `L/h`.
- **Energy Dashboard:** Daily, monthly, and yearly energy counters formatted in `kWh` (`total_increasing` state class).
- **Binary States:** Compressor state, circulation/mixer pump states, and error flags (`running` / `problem` device classes).

---

## ⚙️ Modular DID Selection & Custom Profiles (`vcalobj.did` & `user.did`)

### 1. Modular System Sections
The standard `vcalobj.did` table covers multiple system configurations. Under **Options** in the Web UI, enable only the modules installed in your heating system so only relevant data points are loaded into RAM and published via MQTT:
- **`[BASE]`**: Core heat pump sensors (outdoor temp, flow/return temp, compressor, system pressure)
- **`[HK1]` / `[HK2]` / `[HK3]`**: Heating and mixer circuits 1–3
- **`[DHW]`**: Domestic hot water and circulation
- **`[BUFFER]`**: Buffer tank sensors
- **`[PV_VX3]`**: Photovoltaics & Vitocharge VX3 battery storage (automatically activated on Plug 91)
- **`[SOLAR]`**: Solar thermal system

### 2. Update-Safe Custom DIDs (`user.did`)
To keep custom data points safe across firmware and `vcalobj.did` updates, store your personal additions in a separate `user.did` file under the `[USER]` section and upload it via the Web UI:

```ini
[USER]
{ 9999, "CustomSensor", "My_Custom_Value", 0, FLOAT_TEMP_10, 0, 0, 0x680, 1, 0, 2 }
