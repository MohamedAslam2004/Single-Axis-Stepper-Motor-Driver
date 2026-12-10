<div align="center">
 
<img src="assets/banner.svg" width="100%" alt="ESP32 Single-Axis Stepper Motor Driver"/>
 
<br/>
 
<img src="https://img.shields.io/badge/MCU-ESP32--WROOM--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
<img src="https://img.shields.io/badge/Driver-DRV8825-F5821F?style=for-the-badge" alt="DRV8825"/>
<img src="https://img.shields.io/badge/EDA-KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad"/>
<img src="https://img.shields.io/badge/Interface-USB--C-090909?style=for-the-badge&logo=usb&logoColor=white" alt="USB-C"/>
 
<img src="https://img.shields.io/badge/Supply-12--24V-2EA043?style=flat-square" alt="Supply"/>
<img src="https://img.shields.io/badge/Microstepping-1%2F32-8957E5?style=flat-square" alt="Microstepping"/>
<img src="https://img.shields.io/badge/ERC-0%20errors-brightgreen?style=flat-square" alt="ERC"/>
<img src="https://img.shields.io/badge/DRC-review%20pending-yellow?style=flat-square" alt="DRC"/>
<img src="https://img.shields.io/badge/Status-Design%20Complete-1F6FEB?style=flat-square" alt="Status"/>
<img src="https://img.shields.io/badge/Firmware-Planned-lightgrey?style=flat-square" alt="Firmware"/>
 
<br/><br/>
 
**[Overview](#-project-overview) · [Gallery](#-board-gallery) · [Specs](#-hardware-specifications) · [Architecture](#-hardware-architecture) · [GPIO](#-esp32-gpio-mapping) · [Limit Switches](#-limit-switch-integration) · [Verification](#-design-verification) · [Roadmap](#-roadmap) · [Author](#-author)**
 
</div>
 
<br/>
 
<div align="center">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver%201.png" width="92%" alt="3D render of the ESP32 single-axis stepper motor driver PCB"/>
  <br/>
  <sub><i>KiCad 3D render: ESP32-WROOM-32E, socketed DRV8825, 24 V input, motor output and limit-switch connectors</i></sub>
</div>
 
---
 
## 📸 Project Overview
 
A compact, modular **single-axis stepper controller** built around the **ESP32-WROOM-32E** and a socketed **DRV8825** driver module. Motor control, power regulation, USB-UART programming, protection circuitry and limit-switch interfaces are all integrated on one board.
 
It targets small-scale automation that needs controlled positioning, homing and end-stop protection.
 
<table>
<tr>
<td align="center" width="20%">🔩<br/><b>Linear Slides</b></td>
<td align="center" width="20%">📏<br/><b>Lead-Screw Positioning</b></td>
<td align="center" width="20%">🧪<br/><b>Lab Automation</b></td>
<td align="center" width="20%">💉<br/><b>Syringe Pumps &amp; Dispensers</b></td>
<td align="center" width="20%">🎯<br/><b>Single-Axis Mechanisms</b></td>
</tr>
</table>
 
### 🎯 Design Objectives
 
| | Objective |
| :-: | :-- |
| 🧱 | Compact, modular stepper motor controller |
| 🧠 | ESP32 as the motion-control brain |
| 🔄 | Replaceable DRV8825 driver module |
| 🔬 | Configurable microstepping up to **1/32** |
| 🛑 | MIN / MAX limit-switch interfaces |
| 🔋 | Integrated power-management architecture |
| 🛠️ | Serviceability through accessible connectors and replaceable parts |
 
---
 
## 🖼️ Board Gallery
 
<div align="center">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver.png" width="92%" alt="Top view of the PCB"/>
  <br/>
  <sub><b>Top view</b>: component side with labelled connectors</sub>
</div>
 
<br/>
 
<table>
<tr>
<td align="center" width="50%">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver%201.png" alt="Angled 3D view of the PCB"/>
  <br/><sub><b>Angled 3D view</b></sub>
</td>
<td align="center" width="50%">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver%202.png" alt="Bottom view of the PCB"/>
  <br/><sub><b>Bottom view</b>: routing and through-hole pads</sub>
</td>
</tr>
</table>
 
### 🗺️ Connector Map
 
| Ref | Label | Function |
| :-: | :-- | :-- |
| `J1` | 24V | Main power input (+ / −) |
| `J2` | MOTOR | 4-pin bipolar stepper motor output |
| `J3` | LIMIT_MIN | Minimum limit switch (3-pin screw terminal) |
| `J4` | LIMIT_MAX | Maximum limit switch (3-pin screw terminal) |
| `J5` | EXPANSION | 8-pin header for additional peripherals |
| `J6` | UART | 4-pin UART header |
| `J7` | USB-C | USB-C receptacle for programming |
| `U1` | DRIVER | Socketed Pololu-style DRV8825 breakout |
| `U4` | MCU | ESP32-WROOM-32E (antenna toward the board edge, over a copper keep-out) |
| `SW1` / `BOOT1` | RESET / BOOT | Reset and boot-mode buttons |
 
> [!CAUTION]
> The board silkscreen reads **DO NOT CONNECT/DISCONNECT MOTOR WHILE POWERED!** Hot-plugging a stepper motor can destroy the driver.
 
---
 
## 🧩 Hardware Specifications
 
<table>
<tr>
<td valign="top" width="50%">
 
**🧠 Control & Drive**
 
| Parameter | Specification |
| :-- | :-- |
| Microcontroller | ESP32-WROOM-32E |
| Stepper Driver | DRV8825 carrier |
| Motor Type | 2-phase bipolar stepper |
| Reference Motor | JK42HS40-1204AF-02 |
| Motor Current | 1.2 A / phase |
| Microstepping | Up to 1/32 |
 
</td>
<td valign="top" width="50%">
 
**🔌 Power & Interfaces**
 
| Parameter | Specification |
| :-- | :-- |
| Motor Supply | 12–24 V (24 V nominal) |
| Buck Converter | TI LMR16020 |
| Logic Regulator | AMS1117-3.3 |
| USB-UART | CH340C |
| Programming | USB-C |
| Limit Switches | MIN / MAX, normally closed |
 
</td>
</tr>
</table>
 
| 📐 Board Envelope | 🖥️ Design Tool | 🔩 Mounting |
| :-: | :-: | :-: |
| ≈ **100.05 × 73.30 mm** | **KiCad** | 4 × M3 holes |
 
---
 
## 🏗️ Hardware Architecture
 
```mermaid
flowchart LR
    PC["💻 USB-C<br/>Host PC"] --> CH["CH340C<br/>USB-UART"]
    CH <--> MCU
    subgraph LOGIC["🧠 Logic Domain"]
        MCU["ESP32-WROOM-32E"]
    end
    MCU -- "STEP / DIR / EN<br/>M0-M2" --> DRV["DRV8825<br/>Stepper Driver"]
    DRV -- "FAULT" --> MCU
    DRV --> MOT["🔩 Bipolar<br/>Stepper Motor"]
    LMIN["NC Limit MIN"] --> MCU
    LMAX["NC Limit MAX"] --> MCU
 
    style LOGIC fill:#1f6feb22,stroke:#1f6feb
    style MCU fill:#E7352C,color:#fff,stroke:#E7352C
    style DRV fill:#F5821F,color:#fff,stroke:#F5821F
```
 
| Subsystem | Component | Purpose |
| :-- | :-- | :-- |
| 🧠 **MCU** | ESP32-WROOM-32E | Control and peripheral interfacing |
| ⚙️ **Motor Driver** | DRV8825 | Bipolar stepper motor control |
| 🔽 **Buck Converter** | LMR16020 | 24 V → 5 V conversion |
| 🔋 **LDO** | AMS1117-3.3 | 5 V → 3.3 V regulation |
| 🔌 **USB Interface** | CH340C | USB-to-UART communication |
| 🛡️ **Input Protection** | 2 A fuse, SS34, SMBJ28A TVS | Overcurrent, reverse-polarity and surge protection |
| 🛑 **Limit Inputs** | NC switches | Homing and end-stop detection |
 
### ⚡ Power Architecture
 
```mermaid
flowchart LR
    IN(["24 V Input"]) --> F["Fuse<br/>2 A"] --> RP["Reverse Polarity<br/>Protection (SS34)"] --> TVS["TVS<br/>(SMBJ28A)"]
    TVS --> MD["⚙️ Motor Driver<br/>(DRV8825 VMOT)"]
    TVS --> BUCK["LMR16020<br/>Buck"]
    BUCK -- "5 V" --> LDO["AMS1117-3.3"]
    LDO -- "3.3 V" --> LOG["🧠 ESP32 + Logic"]
 
    style IN fill:#2ea043,color:#fff,stroke:#2ea043
    style MD fill:#F5821F,color:#fff,stroke:#F5821F
    style LOG fill:#E7352C,color:#fff,stroke:#E7352C
```
 
Motor and logic sections share a **common ground net**, with placement and routing chosen to manage switching-current interference.
 
> [!IMPORTANT]
> **Engineering note:** Final TVS selection and power-protection coordination must be verified against the DRV8825's **45 V maximum supply rating**. Regulator thermal performance and supply suitability also still require validation.
 
<details>
<summary><b>📋 Key power components from the BOM</b></summary>
 
<br/>
 
| Ref | Value | Role |
| :-: | :-- | :-- |
| `F1` | 2 A fuse (1812) | Input overcurrent protection |
| `D1` | SS34 | Reverse-polarity protection |
| `D2` | SMBJ28A TVS | Surge / transient protection |
| `D3` | SS36 (60 V) | Buck converter catch diode |
| `U2` | LMR16020PDDA | 24 V → 5 V buck regulator |
| `L1` | 10 µH, Isat ≥ 4 A | Buck inductor |
| `C1` | 100 µF / 50 V | Motor-supply bulk capacitor |
| `U3` | AMS1117-3.3 | 3.3 V logic LDO |
 
Full list: [`Documentation/Single-Axis-Stepper-Motor-Driver.csv`](Documentation/Single-Axis-Stepper-Motor-Driver.csv)
 
</details>
 
---
 
## 🔌 ESP32 GPIO Mapping
 
<table>
<tr>
<td valign="top" width="50%">
 
**⚙️ Motor Control**
 
| Function | GPIO | Signal |
| :-- | :-: | :-- |
| Step Pulse | `26` | STEP |
| Direction | `27` | DIR |
| Driver Enable | `25` | MOTOR_EN |
| Microstep M0 | `32` | M0 |
| Microstep M1 | `33` | M1 |
| Microstep M2 | `23` | M2 |
| Driver Fault | `19` | FAULT |
 
</td>
<td valign="top" width="50%">
 
**🛑 Inputs & Peripherals**
 
| Function | GPIO | Signal |
| :-- | :-: | :-- |
| Minimum Limit | `34` | LIMIT_MIN |
| Maximum Limit | `35` | LIMIT_MAX |
| Status LED | `4` | STATUS_LED |
| I²C SDA | `21` | I2C_SDA |
| I²C SCL | `22` | I2C_SCL |
| UART2 TX | `17` | TX2 |
| UART2 RX | `16` | RX2 |
 
</td>
</tr>
</table>
 
> [!NOTE]
> GPIO34 and GPIO35 are input-only pins on the ESP32 with no internal pull-ups, which is why the limit inputs use external pull-up resistors.
 
<details>
<summary><b>🎛️ Motor control interface details</b></summary>
 
<br/>
 
| Signal | Role |
| :-- | :-- |
| **STEP** | Generates step pulses |
| **DIR** | Controls rotation direction |
| **EN** | Enables or disables the driver |
| **M0 / M1 / M2** | Configure microstepping resolution |
| **FAULT** | Monitors the driver fault indication |
 
</details>
 
---
 
## 🛑 Limit-Switch Integration
 
Two **normally-closed** mechanical switches, `LIMIT_MIN` and `LIMIT_MAX`, provide homing and end-stop protection. Each input has an external pull-up, a series resistor and a capacitor for signal conditioning.
 
### 🧷 Fail-Safe Concept
 
```mermaid
flowchart TD
    A{"Limit input state"} -- "LOW<br/>switch closed" --> B["✅ Normal operation"]
    A -- "HIGH<br/>switch opened" --> C{"Cause"}
    C --> D["🚧 Limit reached"]
    C --> E["✂️ Cable disconnected"]
    D --> F["🛑 Firmware: treat as limit / fault event<br/>block motion further into that limit"]
    E --> F
 
    style B fill:#2ea04333,stroke:#2ea043
    style F fill:#da363333,stroke:#da3633
```
 
A broken or unplugged cable looks identical to a triggered limit, so the system fails **safe** rather than silently.
 
> [!WARNING]
> The firmware must implement the fault response, homing timeout and travel limits for this protection strategy to be effective.
 
---
 
## 🖥️ PCB Design
 
| 📍 Layout | ⚡ Electrical | 🔧 Mechanical |
| :-- | :-- | :-- |
| Component placement and accessibility | Motor-current routing | Driver module replaceability |
| ESP32 antenna clearance | Power and signal return paths | Connector positioning |
| | Decoupling and noise reduction | Mounting hole placement |
 
**✨ Highlights:** socketed DRV8825 carrier · dedicated motor terminal · USB-C programming · BOOT and RESET buttons · expansion header · four M3 mounting holes · clearly labelled connectors
 
---
 
## 🧪 Design Verification
 
| Check | Result | |
| :-- | :-- | :-: |
| **ERC** | 0 errors, 0 warnings | ✅ |
| **DRC** | 1 violation + 5 footprint findings (all reported as warnings), 0 unconnected pads | ⚠️ |
| **Schematic** | Designed | ✅ |
| **PCB Layout** | Designed | ✅ |
| **BOM** | Exported | ✅ |
| **Gerber Outputs** | Generated | ✅ |
 
<details>
<summary><b>🔍 DRC findings in detail</b></summary>
 
<br/>
 
| Finding | Item | Note |
| :-- | :-- | :-- |
| `lib_footprint_mismatch` | `U4`, ESP32-WROOM-32E | Local footprint differs from the `RF_Module` library copy (excluded warning) |
| `footprint_symbol_mismatch` | `U2`, SOIC-8-1EP | Footprint differs from the one given by the symbol (`DDA0008E_N`) |
| `extra_footprint` ×4 | `MH1`–`MH4` | Mounting-hole footprints with no schematic symbol |
 
Source reports: [`DRC.rpt`](Documentation/DRC.rpt) · [`ERC.rpt`](Documentation/ERC.rpt)
 
</details>
 
> [!CAUTION]
> Review and resolve these findings before manufacturing release. CAD rule checks do not replace physical hardware validation.
 
---
 
## 🚀 Roadmap
 
| Stage | Status |
| :-- | :-- |
| Circuit Design | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| Schematic Development | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| PCB Layout | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| Component Selection | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| BOM Generation | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| Gerber Generation | ![Done](https://img.shields.io/badge/-Completed-brightgreen?style=flat-square) |
| DRC Issue Resolution | ![Pending](https://img.shields.io/badge/-Pending-orange?style=flat-square) |
| Hardware Fabrication | ![Pending](https://img.shields.io/badge/-Pending-orange?style=flat-square) |
| Power Stage Validation | ![Pending](https://img.shields.io/badge/-Pending-orange?style=flat-square) |
| Motor Testing | ![Pending](https://img.shields.io/badge/-Pending-orange?style=flat-square) |
| Firmware Development | ![Planned](https://img.shields.io/badge/-Planned-blue?style=flat-square) |
 
```mermaid
flowchart LR
    A["🔧 Resolve DRC<br/>findings"] --> B["🛡️ Validate power<br/>protection"]
    B --> C["🏭 Fabricate &<br/>assemble"]
    C --> D["💾 ESP-IDF<br/>firmware"]
    D --> E["🔄 STEP/DIR<br/>motion control"]
    E --> F["🏠 Automated<br/>homing"]
    F --> G["📈 Current monitoring<br/>& stall detection"]
    G --> H["🚀 Multi-axis<br/>expansion"]
 
    style A fill:#F5821F,color:#fff,stroke:#F5821F
    style H fill:#2ea043,color:#fff,stroke:#2ea043
```
 
- [ ] Resolve remaining PCB design-rule findings
- [ ] Validate the power-protection architecture
- [ ] Fabricate and assemble the PCB
- [ ] Develop embedded firmware using ESP-IDF
- [ ] Implement STEP/DIR motion control
- [ ] Develop automated homing routines
- [ ] Integrate motor current monitoring
- [ ] Explore stall detection
- [ ] Extend the architecture towards multi-axis motion control
 
---
 
## 📂 Repository Structure
 
```text
Single-Axis-Stepper-Motor-Driver/
│
├── 📁 assets/
│   └── banner.svg
│
├── 📁 Documentation/
│   ├── Single-Axis-Stepper-Motor-Driver.csv   (BOM)
│   ├── Single-Axis-Stepper-Motor-Driver.pdf   (schematic)
│   ├── ERC.rpt
│   └── DRC.rpt
│
├── 📁 Hardware/
│   ├── 📁 KiCad Project/
│   │   ├── Single-Axis-Stepper-Motor-Driver.kicad_pro
│   │   ├── Single-Axis-Stepper-Motor-Driver.kicad_sch
│   │   └── Single-Axis-Stepper-Motor-Driver.kicad_pcb
│   │
│   └── 📁 Gerbers/
│       └── Gerber, drill and job files
│
├── 📁 Renders and Images/
│   ├── Stepper_Motor_Driver.png      (top view)
│   ├── Stepper_Motor_Driver 1.png    (angled 3D view)
│   └── Stepper_Motor_Driver 2.png    (bottom view)
│
├── 📘 Design Report.pdf
└── 📄 README.md
```
 
### 📥 Quick Links
 
| 📘 [Design Report](Design%20Report.pdf) | 📐 [Schematic PDF](Documentation/Single-Axis-Stepper-Motor-Driver.pdf) | 🧾 [BOM (CSV)](Documentation/Single-Axis-Stepper-Motor-Driver.csv) | 🏭 [Gerbers](Hardware/Gerbers) | 🖥️ [KiCad Project](Hardware/KiCad%20Project) |
| :-: | :-: | :-: | :-: | :-: |
 
---
 
## 🛠️ Skills Demonstrated
 
<table>
<tr>
<td valign="top" width="33%">
 
**Embedded platforms**
 
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/DRV8825-F5821F?style=flat-square"/>
<img src="https://img.shields.io/badge/CH340C-090909?style=flat-square"/>
 
</td>
<td valign="top" width="33%">
 
**Design & circuits**
 
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Schematic%20Design-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/PCB%20Layout-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/Power%20Design-090909?style=flat-square"/>
 
</td>
<td valign="top" width="33%">
 
**Firmware (planned)**
 
<img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/Embedded%20C%2FC%2B%2B-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/UART%20%7C%20I%C2%B2C-090909?style=flat-square"/>
 
</td>
</tr>
</table>
 
---
 
## 👨‍💻 Author
 
<table>
<tr>
<td align="center" width="200">
  <img src="https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/assets/mohamed-aslam-portrait.webp" width="160" alt="Illustrated portrait of Mohamed Aslam H"/>
</td>
<td valign="middle">
 
### Mohamed Aslam H
 
B.E. Electrical and Electronics Engineering · Sri Krishna College of Technology, Coimbatore · 2027
 
Focused on **firmware, embedded systems, robotics and drones**. I like turning ideas into working hardware: low-level code, sensors and actuators, and testing how a system behaves in the real world.
 
<a href="https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-090909?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
<a href="https://github.com/MohamedAslam2004"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
<a href="https://www.linkedin.com/in/mdaslamh/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:mohamed2004aslam@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/></a>
<a href="https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/assets/mohamed-aslam-resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-E7352C?style=for-the-badge" alt="Resume"/></a>
 
</td>
</tr>
</table>
 
### 🔗 More from my portfolio
 
<table>
<tr>
<td width="50%" valign="top">
 
**⚡ Smart Energy Meter**
 
ESP32-based monitor for live voltage, current, power and energy, with readings sent to a Firebase dashboard.
 
`ESP32` `ESP-IDF` `FreeRTOS` `Firebase`
 
[View source on GitHub ↗](https://github.com/MohamedAslam2004/Smart-Energy-Monitor-Node-ESP32)
 
</td>
<td width="50%" valign="top">
 
**💧 Infusion Monitor & Control**
 
ESP32 system that monitors fluid level and regulates flow through a servo loop, with MQTT and Node-RED alerts.
 
`ESP32` `HX711` `MQTT` `Node-RED`
 
[See it in the portfolio ↗](https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/#projects)
 
</td>
</tr>
</table>
 
---
 
<div align="center">
 
**Designed with KiCad · Built around ESP32 · Focused on Embedded Motion Control**
 
<sub>Engineering is an iterative process. This design will continue to evolve through hardware validation and firmware development.</sub>
 
⭐ *If you find this project useful, consider giving it a star!*
 
</div>
 
