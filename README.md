<div align="center">
 
<img src="assets/banner.svg" width="100%" alt="ESP32 Single-Axis Stepper Motor Driver"/>
 
<img src="https://img.shields.io/badge/MCU-ESP32--WROOM--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
<img src="https://img.shields.io/badge/Driver-DRV8825-F5821F?style=for-the-badge" alt="DRV8825"/>
<img src="https://img.shields.io/badge/EDA-KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad"/>
<img src="https://img.shields.io/badge/Interface-USB--C-090909?style=for-the-badge&logo=usb&logoColor=white" alt="USB-C"/>
 
<img src="https://img.shields.io/badge/Supply-12--24V-2EA043?style=flat-square" alt="Supply"/>
<img src="https://img.shields.io/badge/Microstepping-1%2F32-8957E5?style=flat-square" alt="Microstepping"/>
<img src="https://img.shields.io/badge/ERC-0%20errors-brightgreen?style=flat-square" alt="ERC"/>
<img src="https://img.shields.io/badge/DRC-0%20errors-brightgreen?style=flat-square" alt="DRC"/>
<img src="https://img.shields.io/badge/Design-Complete-1F6FEB?style=flat-square" alt="Design status"/>
<img src="https://img.shields.io/badge/Hardware-Not%20Yet%20Built-F5821F?style=flat-square" alt="Hardware status"/>
<img src="https://img.shields.io/badge/Firmware-Planned-lightgrey?style=flat-square" alt="Firmware"/>
 
<br/>
 
[Overview](#overview) · [Gallery](#gallery) · [Connectors](#connectors) · [Specs](#specs) · [Architecture](#architecture) · [Power](#power) · [GPIO](#gpio) · [Limit Switches](#limits) · [Getting Started](#start) · [Verification](#verification) · [Roadmap](#roadmap) · [Author](#author)
 
<br/><br/>
 
<img src="Renders%20and%20Images/Stepper_Motor_Driver%201.png" width="92%" alt="3D render of the ESP32 single-axis stepper motor driver PCB"/>
<br/>
<sub><i>KiCad 3D render: ESP32-WROOM-32E, socketed DRV8825, 24 V input, motor output and limit-switch connectors</i></sub>
 
</div>
 
> [!NOTE]
> **Project status:** the schematic, PCB layout, BOM and Gerbers are complete and pass ERC/DRC. The board has **not yet been fabricated or powered**, and no firmware exists yet. Electrical choices marked *Open* in [Power](#power) still need validation on hardware.
 
<a id="overview"></a>
 
## 📸 Project Overview
 
A compact, modular single-axis stepper controller built around the **ESP32-WROOM-32E** and a socketed **DRV8825** driver module. Motor control, power regulation, USB-UART programming, input protection and limit-switch interfaces are all integrated on one board.
 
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
 
|     | Objective |
|:---:|-----------|
| 🧱 | Compact, modular stepper motor controller |
| 🧠 | ESP32 as the motion-control brain (Wi-Fi and BLE available for future remote control) |
| 🔄 | Replaceable DRV8825 driver module |
| 🔬 | Configurable microstepping up to 1/32 |
| 🛑 | MIN / MAX limit-switch interfaces with fail-safe wiring |
| 🔋 | Integrated power-management architecture |
| 🛠️ | Serviceability through accessible connectors and replaceable parts |
 
<a id="gallery"></a>
 
## 🖼️ Board Gallery
 
<div align="center">
  <img src="Renders%20and%20Images/Stepper_Motor_Driver.png" width="92%" alt="Top view of the PCB"/>
  <br/>
  <sub><b>Top view</b>: component side with labelled connectors</sub>
</div>
 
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
 
<a id="connectors"></a>
 
## 🗺️ Connector Map
 
| Ref | Label | Function |
|-----|-------|----------|
| J1 | `24V` | Main power input (+ / −) |
| J2 | `MOTOR` | 4-pin bipolar stepper motor output |
| J3 | `LIMIT_MIN` | Minimum limit switch (3-pin screw terminal) |
| J4 | `LIMIT_MAX` | Maximum limit switch (3-pin screw terminal) |
| J5 | `EXPANSION` | 8-pin header for additional peripherals |
| J6 | `UART` | 4-pin UART header (ESP32 UART2) |
| J7 | `USB-C` | USB-C receptacle for programming (CH340C, ESP32 UART0) |
| U1 | `DRIVER` | Socketed Pololu-style DRV8825 breakout |
| U4 | `MCU` | ESP32-WROOM-32E (antenna toward the board edge, over a copper keep-out) |
| SW1 / BOOT1 | `RESET` / `BOOT` | Reset and boot-mode buttons |
 
<!-- TODO: add pin-by-pin tables for J1-J6 (pin 1 marking, signal order, and what the third pin on J3/J4 carries). Source: schematic PDF. -->
Pin-level details for each connector are in the [schematic PDF](Documentation/Single-Axis-Stepper-Motor-Driver.pdf).
 
> [!CAUTION]
> The board silkscreen reads **DO NOT CONNECT/DISCONNECT MOTOR WHILE POWERED!** Hot-plugging a stepper motor can destroy the driver. Also check the DRV8825 module orientation against the silkscreen before first power-up: a reversed module will damage the driver.
 
<a id="specs"></a>
 
## 🧩 Hardware Specifications
 
**Control & drive**
 
| Parameter | Specification |
|-----------|---------------|
| Microcontroller | ESP32-WROOM-32E |
| Stepper driver | DRV8825 carrier module |
| Motor type | 2-phase bipolar stepper |
| Reference motor | JK42HS40-1204AF-02 (NEMA 17 class) |
| Motor current | 1.2 A / phase |
| Microstepping | Full, 1/2, 1/4, 1/8, 1/16, 1/32 |
 
**Power & interfaces**
 
| Parameter | Specification |
|-----------|---------------|
| Motor supply | 12–24 V (24 V nominal) |
| Buck converter | TI LMR16020 (24 V → 5 V) |
| Logic regulator | AMS1117-3.3 (5 V → 3.3 V) |
| USB-UART | CH340C |
| Programming | USB-C |
| Limit switches | MIN / MAX, normally closed |
 
| 📐 Board envelope | 🖥️ Design tool | 🔩 Mounting |
|:---:|:---:|:---:|
| ≈ 100.05 × 73.30 mm | KiCad | 4 × M3 holes |
 
<a id="architecture"></a>
 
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
|-----------|-----------|---------|
| 🧠 MCU | ESP32-WROOM-32E | Control and peripheral interfacing |
| ⚙️ Motor driver | DRV8825 | Bipolar stepper motor control |
| 🔽 Buck converter | LMR16020 | 24 V → 5 V conversion |
| 🔋 LDO | AMS1117-3.3 | 5 V → 3.3 V regulation |
| 🔌 USB interface | CH340C | USB-to-UART communication |
| 🛡️ Input protection | 2 A fuse, SS34, SMBJ28A TVS | Overcurrent, reverse-polarity and surge protection |
| 🛑 Limit inputs | NC switches | Homing and end-stop detection |
 
<a id="power"></a>
 
## ⚡ Power Architecture
 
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
 
Motor and logic sections share a common ground net, with placement and routing chosen to manage switching-current interference.
 
### Power validation checklist
 
These are the items to confirm against datasheets and on hardware before the supply design is considered final.
 
| # | Item | Why it matters | Status |
|---|------|----------------|:------:|
| 1 | **TVS clamping vs DRV8825 rating** | The DRV8825 absolute maximum supply is 45 V. The SMBJ28A's maximum clamping voltage at rated surge current is in the mid-40 V range per its datasheet, leaving little or no margin. Compare the TVS clamp curve with expected surge energy, and consider a lower-voltage part such as SMBJ26A. | Open |
| 2 | **TVS standoff vs supply tolerance** | 28 V standoff leaves limited headroom above a 24 V rail. Confirm real adapter output (unregulated 24 V supplies can sit well above nominal) and TVS leakage at that voltage. | Open |
| 3 | **Series SS34 reverse protection** | A Schottky in the motor path drops roughly 0.4–0.5 V and dissipates heat at motor current. It also blocks regenerative current, so the bulk capacitor (C1) must absorb motor energy on deceleration. Check bus voltage rise during fast stops. | Open |
| 4 | **Fuse selection** | Confirm the 2 A fuse type (fast vs slow-blow) against inrush into C1 and peak supply current at 12 V, where supply current for a given motor load is highest. | Open |
| 5 | **AMS1117 thermal** | With Wi-Fi active the ESP32 draws bursts of a few hundred mA. At 5 V → 3.3 V that is on the order of 0.5–0.8 W in a SOT-223 package, so check copper area and measured temperature rise. | Open |
| 6 | **USB 5 V vs buck 5 V** | Confirm the USB VBUS and buck output cannot back-feed each other when both are connected. | Open |
| 7 | **DRV8825 cooling** | At 1.2 A per phase the module typically needs a heatsink and airflow. | Open |
 
<details>
<summary><b>📋 Key power components from the BOM</b></summary>
 
| Ref | Value | Role |
|-----|-------|------|
| F1 | 2 A fuse (1812) | Input overcurrent protection |
| D1 | SS34 | Reverse-polarity protection |
| D2 | SMBJ28A TVS | Surge / transient protection |
| D3 | SS36 (60 V) | Buck converter catch diode |
| U2 | LMR16020PDDA | 24 V → 5 V buck regulator |
| L1 | 10 µH, Isat ≥ 4 A | Buck inductor |
| C1 | 100 µF / 50 V | Motor-supply bulk capacitor |
| U3 | AMS1117-3.3 | 3.3 V logic LDO |
 
Full list: [Single-Axis-Stepper-Motor-Driver.csv](Documentation/Single-Axis-Stepper-Motor-Driver.csv)
 
</details>
 
<a id="gpio"></a>
 
## 🔌 ESP32 GPIO Mapping
 
| Group | Function | GPIO | Signal | Notes |
|-------|----------|:----:|--------|-------|
| ⚙️ Motor | Step pulse | 26 | `STEP` | One rising edge per microstep |
| ⚙️ Motor | Direction | 27 | `DIR` | |
| ⚙️ Motor | Driver enable | 25 | `MOTOR_EN` | |
| ⚙️ Motor | Microstep M0 | 32 | `M0` | |
| ⚙️ Motor | Microstep M1 | 33 | `M1` | |
| ⚙️ Motor | Microstep M2 | 23 | `M2` | |
| ⚙️ Motor | Driver fault | 19 | `FAULT` | DRV8825 fault output is active-low |
| 🛑 Inputs | Minimum limit | 34 | `LIMIT_MIN` | Input-only, external pull-up |
| 🛑 Inputs | Maximum limit | 35 | `LIMIT_MAX` | Input-only, external pull-up |
| 💡 Peripherals | Status LED | 4 | `STATUS_LED` | |
| 💡 Peripherals | I²C SDA | 21 | `I2C_SDA` | On expansion header |
| 💡 Peripherals | I²C SCL | 22 | `I2C_SCL` | On expansion header |
| 💡 Peripherals | UART2 TX | 17 | `TX2` | J6 header |
| 💡 Peripherals | UART2 RX | 16 | `RX2` | J6 header |
 
> [!NOTE]
> GPIO34 and GPIO35 are input-only pins on the ESP32 with no internal pull-ups, which is why the limit inputs use external pull-up resistors. GPIO16/17 are free on the WROOM-32E (they are reserved for PSRAM only on WROVER modules). None of the mapped pins are boot-strapping pins.
 
<details>
<summary><b>🎛️ Motor control interface details</b></summary>
 
| Signal | Role |
|--------|------|
| `STEP` | Generates step pulses |
| `DIR` | Controls rotation direction |
| `EN` | Enables or disables the driver |
| `M0` / `M1` / `M2` | Configure microstepping resolution |
| `FAULT` | Monitors the driver fault indication |
 
</details>
 
<a id="limits"></a>
 
## 🛑 Limit-Switch Integration
 
Two normally-closed mechanical switches, `LIMIT_MIN` and `LIMIT_MAX`, provide homing and end-stop protection. Each input has an external pull-up, a series resistor and a capacitor for signal conditioning.
 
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
 
A broken or unplugged cable looks identical to a triggered limit, so the system fails safe rather than silently.
 
> [!WARNING]
> The firmware must implement the fault response, homing timeout and travel limits for this protection strategy to be effective. The hardware only reports the switch state.
 
<a id="start"></a>
 
## 🧰 Getting Started
 
> [!NOTE]
> This is the recommended procedure for the first build. It has not yet been exercised on hardware.
 
### 1. Fabricate and assemble
 
1. Send the contents of [`Hardware/Gerbers`](Hardware/Gerbers) to a PCB fabricator.
2. Order parts from the [BOM](Documentation/Single-Axis-Stepper-Motor-Driver.csv).
3. Solder everything **except** the ESP32 and the DRV8825 module first, if you want to test the power rails in isolation.
 
### 2. Power-rail bring-up (no module, no motor)
 
1. Set a bench supply to 12 V with a current limit of about 100 mA, connect to `J1`, and check the 5 V and 3.3 V rails.
2. Raise to 24 V and re-check both rails.
3. Fit the ESP32 and confirm it enumerates over USB-C.
 
### 3. Set the DRV8825 current limit (motor disconnected)
 
Most Pololu-style DRV8825 modules use 0.1 Ω sense resistors, which gives:
 
```
I_limit ≈ 2 × VREF        →   VREF ≈ 0.6 V for a 1.2 A motor
```
 
Fit the module, power the board, measure VREF at the trimmer, and adjust. Start slightly low and increase while checking motor and driver temperature. Confirm the sense-resistor value on your specific module, since clones differ.
 
### 4. Connect the motor and test
 
1. Power down completely and wait for the bulk capacitor to discharge.
2. Connect the motor. Identify coil pairs with a multimeter if the colours are unknown (resistance reads low within a coil and open between coils).
3. Power up and run a low-speed STEP/DIR test.
 
### 5. Flash firmware
 
Plug in USB-C and flash with your tool of choice (ESP-IDF's `idf.py -p <PORT> flash`, or `esptool`). If the host cannot enter the bootloader automatically, hold `BOOT`, tap `RESET`, then release `BOOT`.
 
## 🖥️ PCB Design
 
| 📍 Layout | ⚡ Electrical | 🔧 Mechanical |
|-----------|--------------|---------------|
| Component placement and accessibility | Motor-current routing | Driver module replaceability |
| ESP32 antenna clearance | Power and signal return paths | Connector positioning |
| | Decoupling and noise reduction | Mounting hole placement |
 
✨ **Highlights:** socketed DRV8825 carrier · dedicated motor terminal · USB-C programming · BOOT and RESET buttons · expansion header · four M3 mounting holes · clearly labelled connectors
 
<a id="verification"></a>
 
## 🧪 Design Verification
 
| Check | Result | |
|-------|--------|:-:|
| ERC | 0 errors, 0 warnings | ✅ |
| DRC | 0 errors; all previously identified findings rectified | ✅ |
| Schematic | Complete | ✅ |
| PCB layout | Complete | ✅ |
| BOM | Exported | ✅ |
| Gerber outputs | Generated | ✅ |
| Physical validation | Not yet performed | ⬜ |
 
Source reports: [DRC.rpt](Documentation/DRC.rpt) · [ERC.rpt](Documentation/ERC.rpt)
 
> [!CAUTION]
> CAD rule checks do not replace physical hardware validation. See the [power validation checklist](#power).
 
<a id="roadmap"></a>
 
## 🚀 Roadmap
 
| Stage | Status |
|-------|:------:|
| Circuit design | ✅ Done |
| Schematic development | ✅ Done |
| PCB layout | ✅ Done |
| Component selection | ✅ Done |
| BOM generation | ✅ Done |
| Gerber generation | ✅ Done |
| DRC issue resolution | ✅ Done |
| Power-protection validation | ⬜ Planned |
| Hardware fabrication | ⬜ Planned |
| Motor testing | ⬜ Planned |
| Firmware development | ⬜ Planned |
 
```mermaid
flowchart LR
    A["🛡️ Validate power<br/>protection"] --> B["🏭 Fabricate &<br/>assemble"]
    B --> C["🧪 Bring-up &<br/>motor testing"]
    C --> D["💾 ESP-IDF<br/>firmware"]
    D --> E["🔄 STEP/DIR<br/>motion control"]
    E --> F["🏠 Automated<br/>homing"]
    F --> G["📈 Current monitoring<br/>& stall detection"]
    G --> H["🚀 Multi-axis<br/>expansion"]
 
    style A fill:#F5821F,color:#fff,stroke:#F5821F
    style H fill:#2ea043,color:#fff,stroke:#2ea043
```
 
## 📂 Repository Structure
 
```text
Single-Axis-Stepper-Motor-Driver/
│
├── assets/
│   └── banner.svg
│
├── Documentation/
│   ├── Single-Axis-Stepper-Motor-Driver.csv   (BOM)
│   ├── Single-Axis-Stepper-Motor-Driver.pdf   (schematic)
│   ├── ERC.rpt
│   └── DRC.rpt
│
├── Hardware/
│   ├── KiCad Project/
│   │   ├── Single-Axis-Stepper-Motor-Driver.kicad_pro
│   │   ├── Single-Axis-Stepper-Motor-Driver.kicad_sch
│   │   └── Single-Axis-Stepper-Motor-Driver.kicad_pcb
│   │
│   └── Gerbers/
│       └── Gerber, drill and job files
│
├── Renders and Images/
│   ├── Stepper_Motor_Driver.png      (top view)
│   ├── Stepper_Motor_Driver 1.png    (angled 3D view)
│   └── Stepper_Motor_Driver 2.png    (bottom view)
│
├── Design Report.pdf
└── README.md
```
 
## 📥 Quick Links
 
| 📘 [Design Report](Design%20Report.pdf) | 📐 [Schematic PDF](Documentation/Single-Axis-Stepper-Motor-Driver.pdf) | 🧾 [BOM (CSV)](Documentation/Single-Axis-Stepper-Motor-Driver.csv) | 🏭 [Gerbers](Hardware/Gerbers) | 🖥️ [KiCad Project](Hardware/KiCad%20Project) |
|:---:|:---:|:---:|:---:|:---:|
 
## 🛠️ Skills Demonstrated
 
<table>
<tr>
<td valign="top" width="33%">
<b>Embedded platforms</b><br/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/DRV8825-F5821F?style=flat-square"/>
<img src="https://img.shields.io/badge/CH340C-090909?style=flat-square"/>
</td>
<td valign="top" width="33%">
<b>Design &amp; circuits</b><br/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Schematic%20Design-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/PCB%20Layout-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/Power%20Design-090909?style=flat-square"/>
</td>
<td valign="top" width="33%">
<b>Firmware (planned)</b><br/>
<img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/Embedded%20C%2FC%2B%2B-090909?style=flat-square"/>
<img src="https://img.shields.io/badge/UART%20%7C%20I%C2%B2C-090909?style=flat-square"/>
</td>
</tr>
</table>
 
<a id="author"></a>
 
## 👨‍💻 Author
 
<table>
<tr>
<td align="center" width="200">
  <img src="https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/assets/mohamed-aslam-portrait.webp" width="160" alt="Illustrated portrait of Mohamed Aslam H"/>
</td>
<td valign="middle">
 
**Mohamed Aslam H**
B.E. Electrical and Electronics Engineering · Sri Krishna College of Technology, Coimbatore · 2027
 
Focused on firmware, embedded systems, robotics and drones. I like turning ideas into working hardware: low-level code, sensors and actuators, and testing how a system behaves in the real world.
 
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
 
[View source on GitHub ↗](https://github.com/MohamedAslam2004)
 
</td>
<td width="50%" valign="top">
 
**💧 Infusion Monitor & Control**
 
ESP32 system that monitors fluid level and regulates flow through a servo loop, with MQTT and Node-RED alerts.
 
`ESP32` `HX711` `MQTT` `Node-RED`
 
[See it in the portfolio ↗](https://mohamedaslam2004.github.io/Mohamed-Aslam-H-Portfolio/)
 
</td>
</tr>
</table>
 
## 📄 License
 
<!-- TODO: add a LICENSE file and state it here. Common choices: CERN-OHL-P-2.0 or CERN-OHL-S-2.0 for the hardware files, MIT or Apache-2.0 for future firmware. -->
License to be added.
 
<div align="center">
 
Designed with KiCad · Built around ESP32 · Focused on Embedded Motion Control
 
<sub>Engineering is an iterative process. This design will continue to evolve through hardware validation and firmware development.</sub>
 
⭐ If you find this project useful, consider giving it a star!
 
</div>
 
