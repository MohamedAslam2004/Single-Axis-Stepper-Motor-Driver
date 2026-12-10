<div align="center">
 
# ⚡ ESP32 Single-Axis Stepper Motor Driver
 
### A custom PCB for embedded motion control and automation
 
<br/>
 
<img src="https://img.shields.io/badge/MCU-ESP32--WROOM--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
<img src="https://img.shields.io/badge/Driver-DRV8825-F5821F?style=for-the-badge" alt="DRV8825"/>
<img src="https://img.shields.io/badge/EDA-KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad"/>
<img src="https://img.shields.io/badge/Interface-USB--C-1F6FEB?style=for-the-badge&logo=usb&logoColor=white" alt="USB-C"/>
 
<img src="https://img.shields.io/badge/Supply-12--24V-success?style=flat-square" alt="Supply"/>
<img src="https://img.shields.io/badge/Microstepping-1%2F32-blueviolet?style=flat-square" alt="Microstepping"/>
<img src="https://img.shields.io/badge/ERC-0%20errors-brightgreen?style=flat-square" alt="ERC"/>
<img src="https://img.shields.io/badge/DRC-review%20pending-yellow?style=flat-square" alt="DRC"/>
<img src="https://img.shields.io/badge/Status-Design%20Complete-informational?style=flat-square" alt="Status"/>
 
<br/><br/>
 
**[Overview](#-project-overview) · [Specs](#-hardware-specifications) · [Architecture](#-hardware-architecture) · [GPIO](#-esp32-gpio-mapping) · [Limit Switches](#-limit-switch-integration) · [Verification](#-design-verification) · [Roadmap](#-roadmap)**
 
</div>
 
---
 
<div align="center">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver_1.png" width="90%" alt="3D render of the ESP32 single-axis stepper motor driver PCB"/>
  <br/>
  <sub><i>KiCad 3D render: ESP32-WROOM-32E, socketed DRV8825, 24 V input, motor output and limit-switch connectors</i></sub>
</div>
 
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
 
---
 
## 🎯 Design Objectives
 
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
 
| 📐 Board Envelope | 🖥️ Design Tool |
| :-: | :-: |
| ≈ **100.05 × 73.30 mm** | **KiCad** |
 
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
| 🛡️ **Input Protection** | SS34 | Reverse-polarity protection |
| 🛑 **Limit Inputs** | NC switches | Homing and end-stop detection |
 
### ⚡ Power Architecture
 
```mermaid
flowchart LR
    IN(["24 V Input"]) --> F["Fuse"] --> RP["Reverse Polarity<br/>Protection (SS34)"] --> TVS["TVS<br/>Protection"]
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
 
Developed in KiCad with attention to:
 
| 📍 Layout | ⚡ Electrical | 🔧 Mechanical |
| :-- | :-- | :-- |
| Component placement and accessibility | Motor-current routing | Driver module replaceability |
| ESP32 antenna clearance | Power and signal return paths | Connector positioning |
| | Decoupling and noise reduction | Mounting hole placement |
 
### ✨ Design Highlights
 
- 🔌 Socketed DRV8825 carrier
- 🔩 Dedicated motor output terminal
- 🔋 USB-C programming interface
- 🔘 BOOT and RESET push buttons
- 🧩 Expansion header for additional peripherals
- 📐 Four M3 mounting holes
- 🏷️ Clearly labelled connectors and interfaces
- ⚠️ On-board silkscreen warning: *DO NOT CONNECT/DISCONNECT MOTOR WHILE POWERED!*
 
### 🖼️ Board Gallery
 
<div align="center">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver.png" width="88%" alt="Top view of the PCB"/>
  <br/>
  <sub><b>Top view</b>: component side with labelled connectors</sub>
</div>
 
<br/>
 
<table>
<tr>
<td align="center" width="50%">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver_1.png" alt="Angled 3D view of the PCB"/>
  <br/><sub><b>Angled 3D view</b></sub>
</td>
<td align="center" width="50%">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver_2.png" alt="Bottom view of the PCB"/>
  <br/><sub><b>Bottom view</b>: routing and through-hole pads</sub>
</td>
</tr>
</table>
 
### 🗺️ Connector Map
 
| Ref | Label | Function |
| :-: | :-- | :-- |
| `J1` | 24V | Main power input (+ / −) |
| `J2` | MOTOR | 4-pin bipolar stepper motor output |
| `J3` | LIMIT_MIN | Minimum limit switch (3-pin) |
| `J4` | LIMIT_MAX | Maximum limit switch (3-pin) |
| `J5` | EXPANSION | Header for additional peripherals |
| `J6` | UART | 4-pin UART header |
| `U1` | DRIVER | Socketed DRV8825 carrier |
| `U4` | MCU | ESP32-WROOM-32E (antenna toward the board edge, over a copper keep-out) |
| `SW1` / `BOOT1` | RESET / BOOT | Programming and reset buttons |
 
---
 
## 🧪 Design Verification
 
| Check | Result | |
| :-- | :-- | :-: |
| **ERC** | 0 errors, 0 warnings | ✅ |
| **DRC** | Findings present in supplied report | ⚠️ |
| **Schematic** | Designed | ✅ |
| **PCB Layout** | Designed | ✅ |
| **BOM** | Exported | ✅ |
| **Gerber Outputs** | Generated | ✅ |
 
> [!CAUTION]
> The design report records zero DRC errors, but the supplied DRC report contains **one reported violation and five footprint-related errors**. These discrepancies must be reviewed and resolved before manufacturing release.
>
> CAD rule checks do not replace physical hardware validation.
 
---
 
## 🚀 Roadmap
 
### Current Status
 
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
 
### Path Forward
 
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
ESP32-Single-Axis-Stepper-Motor-Driver/
│
├── 📁 Documentation/
│   ├── BOM
│   ├── ERC Report
│   ├── DRC Report
│   └── Circuit Documentation
│
├── 📁 Hardware/
│   ├── 📁 KiCad Project/
│   │   ├── Project Configuration
│   │   ├── Schematic
│   │   └── PCB Layout
│   │
│   └── 📁 Manufacturing/
│       └── Gerber and Drill Files
│
├── 📁 Renders and Images/
│   ├── Stepper_Motor_Driver.png      (top view)
│   ├── Stepper_Motor_Driver_1.png    (angled 3D view)
│   └── Stepper_Motor_Driver_2.png    (bottom view)
│
├── 📘 Design Report.pdf
└── 📄 README.md
```
 
---
 
## 🛠️ Tools & Technologies
 
<div align="center">
 
<img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad"/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
<img src="https://img.shields.io/badge/DRV8825-F5821F?style=for-the-badge" alt="DRV8825"/>
<img src="https://img.shields.io/badge/PCB-Design-1F6FEB?style=for-the-badge" alt="PCB Design"/>
<img src="https://img.shields.io/badge/Embedded-Systems-2EA043?style=for-the-badge" alt="Embedded Systems"/>
 
</div>
 
---
 
## 📄 Project Documentation
 
For the complete design methodology, component selection, schematic, PCB layout, power architecture and proposed hardware test plan:
 
<div align="center">
 
### [📘 Single-Axis Stepper Motor Driver: Design Report](Design%20Report.pdf)
 
</div>
 
---
 
## 👨‍💻 Author
 
<div align="center">
 
**Mohamed Aslam H**
 
B.E. Electrical and Electronics Engineering · 2027
 
*Embedded Systems · Firmware Development · Electronics Design · Robotics · Intelligent Hardware*
 
</div>
 
---
 
<div align="center">
 
**Designed with KiCad · Built around ESP32 · Focused on Embedded Motion Control**
 
<sub>Engineering is an iterative process. This design will continue to evolve through hardware validation and firmware development.</sub>
 
⭐ *If you find this project useful, consider giving it a star!*
 
</div>
 
