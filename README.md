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
8. [3D Model](#-3d-model)
9. [Challenges & Lessons Learned](#-challenges--lessons-learned)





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

<p align="center">
  <img src="https://github.com/user-attachments/assets/3fd22fc8-e351-4cde-a5e8-86614333a9a0" width="60%"/>
</p>
<p align="center"><b>Figure 5: Top Layer  </b></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8d5f8383-881d-41fe-8121-2e8902e3d0f4"width="60%"/>
</p>
<p align="center"><b>Figure 6: Layer 2 ( GND Plane )  </b></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/db4b7172-ae78-4469-99f6-f8fae0ee653e"width="60%"/>
</p>
<p align="center"><b>Figure 7: Layer 3 ( Power Polygons )  </b></p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/462db814-176a-4571-8142-d05e316221a2"width="60%"/>
</p>
<p align="center"><b>Figure 8: Bottom Layer </b></p>





## 🧠 Challenges & Lessons Learned
 
| Challenge | What I learned |
|-----------|----------------|
| Micro ROS agent wasn't running while using USB OTG | By default, standard ESP32 micro-ROS libraries target the external USB-to-UART bridge chip , which ignores the native USB OTG port. |
| Couldn't use more than 8 PWM channel  | Next time when using MCU in project I should check that the Connectivity interfaces: suitable for my application as ESP32-S3 support LED PWM controller, up to 8 channels only |
| Silk screen was too small | That important text should be not less than 0.7mm in text height to be obvious |





 





