
# Control Unit Rev A PCB — ESP32-S3 
 
**A 4-layer PCB for or controlling the motion of  the Underwater Remotely Operated Vehicle (ROV) by sending  and receiving feedback from various sensors.**

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d92d8d9b-7b69-4f24-af76-6f64e09dc0a8"width="400" >
      <br>
      <strong>Render</strong>
      <br>
   </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/fe6af947-7586-4fe9-8159-e46ff6e72ec0"width="400" >
      <br>
      <strong>Real Life</strong>
      <br>  
      <em> Integrated in the System </em>
   </td>
  </tr>
</table>



## 📑 Table of Contents
 
1. [Overview](#-overview)
2. [My Role & Contribution](#-my-role--contribution)
3. [Key Features & Specifications](#-key-features--specifications)
6. [Schematic Design](#-schematic-design)
7. [PCB Layout](#-pcb-layout)
8. [Bill of Materials](#-bill-of-materials-bom)
9. [Manufacturing](#-manufacturing)
10. [Assembly & Bring-Up](#-assembly--bring-up)
11. [Testing & Results](#-testing--results)
12. [Challenges & Lessons Learned](#-challenges--lessons-learned)
13. [Skills Demonstrated](#-skills-demonstrated)
14. [Repository Structure](#-repository-structure)
15. [How to Reproduce](#-how-to-reproduce)
16. [Future Improvements](#-future-improvements)
17. [Contact](#-contact)




## 📌 Overview
The Control Unit Board contains the microcontroller (ESP32), which is responsible for controlling the motion of the ROV by sending signals to the Electronic Speed Controller (ESC) and receiving feedback from various sensors, including the IMU, magnetometer, temperature, pressure, and  leakage sensors.
**Project at a glance**
 
| Item | Details |
|------|---------|
| **Project type** | UniversityTechincal Tea |
| **Duration** | 3 weeks (Oct 2025)  |
| **Board size** | 80 mm × 80 mm |
| **Layers** | 4 (Signal / GND / Power/ Signal) |
| **EDA tool** | Altium Designer  |
| **Fabrication** | JLCPCB  |
| **Status** | ✅ Designed · ✅ Assembled · ✅ Tested |

## 👤 My Role & Contribution

- Component Selection
- Symbol and Footprint Creation
- Captured Schematic
- Did PCB layout, routing and design-rule check (DRC)
- Hand-soldered / using soldering iron and hot air soldering staion
- Debugged and validated the hardware
- Wrote the firmware / simple test code using Arduino IDE



## ✨ Key Features & Specifications

 
| Parameter | Value |
|-----------|-------|
| **Microcontroller** | ESP32-S3-WROOM-1-N16R2 |
| **Input voltage** | 5 V |
| **Operating voltage** | 3.3 V |
| **Max current** | 500 mA |
| **Interfaces** | UART, SPI, I²C, USB |
| **Connectors** | USB-C, JST-XH, KF, pin headers |
| **Protection** | ESD, Fuse, Load Switch, GPIO Buffer |


## 📐 Schematic Design

<p align="center">
  <img src="https://github.com/user-attachments/assets/34128a52-2eef-426c-ab2c-b120680a2b96"width="80%"/>
</p>
<p align="center"><b>Figure 1: Schematic Block Digram </b></p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/9006c63f-0825-4a59-9d49-c219bbe1f219" width="80%"/>
</p>
<p align="center"><b>Figure 2: USB to TTL </b></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3ad7911e-6941-466d-b11f-c741b3c1b3f9"width="80%"/>
</p>
<p align="center"><b>Figure 3: USB OTG </b></p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/6323742e-2d03-441d-9c24-6317f908c58e"width="80%"/>
</p>
<p align="center"><b>Figure 4: Power Selection & Regulation </b></p>



## 🛠️ PCB Layout & Design Decisions




 





