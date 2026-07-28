# Compact nRF52840 BLE Beacon base (50x32mm)

Quick backup of a simple 4-layer BLE beacon using Minew MS88SF2 (nRF52840) module. 
Built for long-term use (can last up to 10 years depending on use), has to sealed (ex: potting resin).

Will be used qs base for multi-sensor version.

## Hardware Overview
* **Size:** 50 mm x 32 mm
* **Power:** CR123A Lithium battery (Keystone 1051 holder).
* **Antenna:** External Molex 2140610150 flexible FPC connected via U.FL. No onboard RF microstrip matching needed.
* **Power Optimization:** * P-MOSFET (BSP315P) for reverse polarity protection with near-zero voltage drop.
  * Gated N-MOSFET (2N7000) to completely cut off the battery voltage divider during deep sleep.

---

## Visuals
![Schematic](./images/beacon_schematic.svg)
![PCB Layout](./images/beacon_single_pcb.png)
![3D Render Front](./images/beacon_single_3D_view.svg)
![3D Render Back](./images/beacon_single_3D_view_back.svg)

---

## Pin Mapping (nRF52840 GPIOs)

Use these pins in the code:
### Peripherals
| Component | Description | nRF52840 GPIO | MS88SF2 Pin | Config |
| :--- | :--- | :--- | :--- | :--- |
| **D1** | Diagnostic LED | `P0.04` | Pin 7 | Active LOW |
| **T1** | ADC Bridge Switch (2N7000) | `P0.29` | Pin 5 | Active HIGH |
| **ADC** | Battery Voltage Read | `P0.02` / `AIN0` | Pin 4 | Analog Input 0.5Vbat |

### SWD Programming Header (J1)
Standard SWD header pins to flash the board before sealing it.
| J1 Pin | Function | MS88SF2 Connection |
| :--- | :--- | :--- |
| **1** | VDD | Protected VDD Line |
| **2** | SWDIO | Pin 25 (`SWDIO`) |
| **3** | GND | Ground Plane |
| **4** | SWDCLK | Pin 26 (`SWDCLK`) |
| **5** | NC | Unconnected |

---

## Potting & Assembly Notes
* **Sealing:** Use an RF-transparent polyurethane resin (like Electrolube UR5604) to protect everything from high moisture environments.
* **Important:** Flash your firmware via the SWD header *before* pouring the resin. Make sure the diagnostic LED (`P0.04`) is turned off or set to floating input in your final code, or it will slowly drain the battery.
