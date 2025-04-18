# PVA Tech Note

## SMR - OEM Setup – Hardware Configuration and OEM Settings

---

## Hardware Configuration

### Download Drive Program(s) – Technosoft

1. **Verify Hardware ID switches are set correctly**
   - Dipswitch 1–8 orientation: back-to-front of drive, or inside-to-outside of cabinet.
   - `1 = ON` (pushed left), `0 = OFF` (pushed right)
   - Example: `10000011` → Hardware ID: 3, CAN Enabled
   - Bits are in reverse order: Dipswitch 8 = ID-Bit0

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup1.png)

2. **Verify CAN/TML Switch**
   - Dipswitch 1: CANopen Enable → **ON for all drives**

3. **Final Switch Settings**
   - Amp 1: `10000011` → ID 3
   - Amp 2: `10000100` → ID 4
   - Amp 3: `10000101` → ID 5
   - *Note: Must power cycle if switch settings are changed.*

4. **Connect to drive**
   - Use serial cable from PC to drive

5. **Download Configuration Files**
   - Current firmware: Rev I
   - File location: `T:\\PLC Modules\\SMR\\Ver 1.2.0\\Components`
     - `SMR_Technosoft_Amp1_Config_Ver_1.1` → Right pump (facing HMI)
     - `SMR_Technosoft_Amp2_Config_Ver_1.1` → Left pump (facing HMI)
     - `SMR_Technosoft_Amp3_Config_Ver_1.0` → Dynamic Mixer

6. **Download Procedure**
   - Copy folders to: `C:\\Program Files (x86)\\Technosoft\\ESM\\Projects`
   - Open **EasyMotion Studio**
     - Menu: `Communication → Setup`
     - Set:
       - Channel: RS232
       - Protocol: CANOpen
       - Port: COM# (check Device Manager)
       - Baud Rate: 115200
       - Axis ID: corresponds to connected amp
     - Status bar should show **Online**
   - Open drive-specific project
   - Go to: `Application → Setup → Download to Drive/Motor`
   - Click red "X" to reset drive when complete
   - Repeat for other drives as needed

### Download Drive Program(s) – Kollmorgen

1. **Connect PC to Amp 1 using Ethernet**
   - *Note: Amp 1 = left drive when looking into the electrical cabinet*

2. **Download Configuration Files**
   - Firmware version: `M_02-12-00-001`
   - File location: `T:\\PLC Modules\\SMR\\Ver 1.3.0\\Components`
     - Project file: `SMR_Kollmorgen_Config_Ver_1.1`
   - Copy folder to any local directory

3. **Open Kollmorgen WorkBench**
   - Recommended version: `2.7.0.5821`

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup2.png)

4. **Load and Connect**
   - Open local project file

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup3.png)
   - In the **Motion** menu, select `Amp 1`

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup4.png)
   - Under **Physical Device**, click `Browse` to detect drives

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup5.png)
   - Select the correct drive and press `OK`
     - *Note: IP/Name may differ from saved project*

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup6.png)
   - Press **Connect**

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup7.png)

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup8.png)

5. **Parameter Sync**
   - If prompted, choose **Download** option and press `OK`

6. **Save to Device**
   - Press `Save to Device` to apply settings

7. **Repeat for Amp 2**
   - Switch Ethernet cable to second drive
   - Select `Amp 2` in Motion menu
   - Repeat steps to connect, sync, and save settings

8. **Finalize**
   - Once both drives are complete, and PLC/B&R are configured, **cycle system power** to initialize communication

## Download PLC Project

### 1. Connect to PLC – USB Cable

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup9.png)
- Connect USB cable from PC to the PLC
- In UniLogic, click **‘PC - PLC Communication’** under the **‘PLC’** menu to verify connection
- The PLC should appear in the list if connected properly

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup10.png)
---

### 2. UniLogic Software Download

- In UniLogic:
  - Go to **‘PLC’** menu
  - Click the dropdown under **‘Download’**
  - Select **‘Full Download with Upload’**

This will:
- Download the project
- Include an uploadable copy
- Transfer all media and user manual files to the PLC

---

### 3. DataTable Downloads

- After downloading the main program:
  - Scroll to the bottom of the **Solution Explorer**
  - Select `Recipe Table`

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup11.png)
  - Then go to `Data Tables` → **Write All DT values to PLC**

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup12.png)

This loads default values into all dispense recipes.

- Then select `Workbench Table` in the Solution Explorer and repeat
  - *Note: Only required if the system is standalone and includes a workbench table*

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup13.png)
---

## Set PLC Real Time Clock (RTC)

6. **Set the PLC’s internal clock to match your PC**

- Ensure communication with the PLC is active
- Click the **Unistream Management** icon
- Select **‘Set RTC’** from the dropdown

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup14.png)
## User Login and Entering OEM Setup

### 1. Logging in as OEM User

- Press the **Login** button on the Home screen
- In the popup list, tap the **blank field at the top** and manually enter the username
![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup15.png)

#### OEM User
- **Username:** PVA  
- **Password:** 4544  
  - *Note: Username must be ALL CAPS*

#### Other Users
| Role        | Password           |
|-------------|--------------------|
| Operator    | 1111               |
| Technician  | 2222               |
| Manager     | 3333               |
| Customer    | Temporary Password |

---

### 2. Entering OEM Setup

- Once logged in, the **OEM access** button will appear in the bottom-left corner of the Home screen

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup16.png)
## Accessing UniApps Menu

1. **Ensure you're logged in as an OEM user**
2. **Press and hold** the top-right corner of the HMI screen
3. When a dropdown appears, tap **‘UniApps’** to enter the system menu

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup17.png)
![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup18.png)
## Exiting UniApps Menu

1. While in UniApps, **press and hold** the top-right corner of the HMI screen
2. When the dropdown appears, tap **‘UserApp’** to return to the main program

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup19.png)
![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup20.png)
## OEM Settings

### Dispense Pump Selection: Servo Metering Rod (SMR)

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup21.png)
| Setting                     | Description                                                                 | Default     |
|-----------------------------|-----------------------------------------------------------------------------|-------------|
| Gearbox Ratio               | Ratio between motor and ballscrew                                           | 1.68:1      |
| Motor Encoder (cnts/rev)    | Encoder counts per full motor revolution                                    | 65536       |
| Ballscrew (ml/rev)          | Material displaced per screw revolution                                     | 5.067       |
| Rod Capacity (ml)           | Max displaced volume from full piston stroke                                | 200.00      |
| Unload Max Lvl (ml)         | Max position used during pressure unload routine                            | 200.00      |
| Max Speed (cnts/sec)        | Maximum travel speed                                                        | 1,500,000   |
| Accel/Decel (cnts/sec²)     | Acceleration and deceleration speed                                         | 30,000,000  |
| Max Pressure (psi)          | Max transducer range                                                        | 5000        |
| Over Pressure PSI (psi)     | Process pressure fault limit                                                | 1000        |
| Actual Max Flow Rate (ml/min)| Calculated max flow based on current settings (read-only)                 | —           |
| Peak Torque (amps)          | Maximum drive torque for scaling                                            | 30.00       |
| Over Torque (amps)          | Fault limit for drive torque                                                | 25.00       |
| Preload Rate (ml/min)       | Flow rate during preload                                                    | 42.00       |
| Slow Preload Rate (ml/min)  | Used when approaching pressure target to prevent overshoot                 | 25.00       |
| Unload Rate (ml/min)        | Flow rate during pressure unload                                            | 25.00       |
| Max Over Preload (%)        | Allowable pressure over target before unload is triggered                   | 10%         |
| Slow Preload Window (%)     | Range near target pressure where speed reduces to slow preload rate         | 15%         |
| Preload/Unload Timeout (s)  | Fault time for preload or unload                                            | 15 sec      |
| Refill Timeout (s)          | Fault time for refill routine                                               | 60 sec      |

### Material Supply Type

Each pump’s material supply can be configured independently.

To set it:
- Tap the **white pump name box** to open the dropdown list
- Select the appropriate **Material Supply Type**

---

#### 1. Tank Supply

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup22.png)
| Setting                | Description                                                                                  | Default   |
|------------------------|----------------------------------------------------------------------------------------------|-----------|
| PSI Feedback           | Enables material tank pressure feedback                                                     | Disabled  |
| PSI Setpoint           | Enables E-P regulator for closed-loop material pressure control                             | Disabled  |
| Max PSI (psi)          | Max material supply pressure (requires PSI Feedback to be enabled)                          | 145       |
| Agitator               | Enables agitator motor inside tank                                                          | Disabled  |
| Vacuum Pump            | Enables vacuum degas routines for material tank                                             | Disabled  |
| Material Level Type    | - Low Level Sensor / Tank Float (digital)  <br> - Low Level Scale (Rinstrum or Gram)         | Float     |
| Max Material Weight (lbs) | Display range for HMI weight gauge (only with Rinstrum or Gram scales)                   | 100       |
| Vent Time (sec)        | Delay time before vacuum starts (only used when Vacuum Pump is enabled)                     | 30        |

#### 2. Cartridge Supply

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup23.png)
| Setting                | Description                                                                                  | Default   |
|------------------------|----------------------------------------------------------------------------------------------|-----------|
| PSI Feedback           | Enables material pressure feedback                                                           | Disabled  |
| PSI Setpoint           | Enables E-P regulator for closed-loop material pressure control                             | Disabled  |
| Max PSI (psi)          | Max material supply pressure (requires PSI Feedback to be enabled)                          | 70        |
| Color Sensor           | Enables cartridge material color sensor                                                     | Disabled  |

#### 3. Pail Pump Supply

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup24.png)
| Setting                | Description                                                                                  | Default   |
|------------------------|----------------------------------------------------------------------------------------------|-----------|
| PSI Feedback           | Enables material tank pressure feedback                                                     | Disabled  |
| PSI Setpoint           | Enables E-P regulator for material supply control                                           | Disabled  |
| Max PSI (psi)          | Max material supply pressure (requires PSI Feedback)                                        | 70        |
| Material Level Type    | Same options as tank supply (Float, Rinstrum, Gram)                                         | Float     |
| Max Material Weight (lbs) | Display range for HMI weight gauge (only with Rinstrum or Gram scales)                   | 100       |

### Material Dispense Settings

---
![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup25.png)
#### 1. Standalone System

| Setting                     | Description                                                                 | Default     |
|-----------------------------|-----------------------------------------------------------------------------|-------------|
| Atom Air                    | Enables atomizing air at the valve                                          | Disabled    |
| Hand Trigger                | Enables physical hand trigger input                                         | Disabled    |
| Foot Pedal                  | Enables foot pedal input                                                    | Disabled    |
| Pressure Feedback           | Enables pressure monitoring at the dispense valve                          | Disabled    |
| Max Pressure (psi)          | Valve pressure limit                                                        | 3000        |
| Over Pressure PSI (psi)     | Fault limit for dispense pressure                                          | 2000        |
| Workbench                   | Enables remote workbench table support                                     | Disabled    |
| Encoder Axis                | Enables axis tracking for workbench arm                                    | Disabled    |
| Max Positions               | Max programmable workbench positions                                       | 100         |
| Autopurge                   | Enables automatic valve purging                                            | Disabled    |
| Autopurge Position Check    | Select purge location logic: None, Sensor, Fault                           | None        |
| Time to Fault (sec)         | Timeout if valve not in correct purge position                             | 10          |
| Dynamic Mixer               | Enables dynamic mixing at valve                                            | Disabled    |
| Max Speed (cnts/sec)        | Max speed of valve axis                                                    | 250000      |
| Acceleration (cnts/sec²)    | Valve axis acceleration                                                    | 150000      |
| Peak Torque (amps)          | Max torque for valve axis drive                                            | 40.00       |
| Over Torque (amps)          | Fault limit for valve drive torque                                         | 14.50       |

#### 2. Integrated System

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup26.png)
| Setting                     | Description                                                                 | Default     |
|-----------------------------|-----------------------------------------------------------------------------|-------------|
| Local Valve                 | Enables local valve use on SMR (separate from platform)                     | Disabled    |
| Local Dynamic Mixer         | Enables mixer for the local valve                                           | Disabled    |
| Dispense Cart               | Enables dispense cart I/O and control                                       | Disabled    |
| Note                        | Dispense cart provides additional remote I/O features                       | —           |

## System IO

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup27.png)
> Note: Some IO points also appear on the Workbench page.  
> - **Inputs/Outputs Page** = SMR main cabinet  
> - **Workbench Page** = Workbench-specific IO  

---

### Inputs

- Inputs may overlap but serve different purposes depending on configuration  
  e.g., **Pneumatic Cartridge Full** and **Servo Cartridge Low** can share a pin if not active at the same time

---

### Outputs

- Standard digital outputs displayed per cabinet configuration

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup28.png)
---

### Analog

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup29.png)
#### Analog Inputs
- Raw fields show the current voltage reading  
- Max value (`32767`) typically means no sensor connected (floating input)  
- Scale: 0 – 32767 = 0 – 10V


#### Analog Outputs
- Show current analog signal value being sent
- Same scaling applies: 0 – 32767 = 0 – 10V  


---

### Analog Calibration
![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup30.png)

| Field                      | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| Select Analog             | Scroll through analog channels or tap box for dropdown                     |
| Exit                      | Close calibration menu                                                      |
| Range Zero – Raw          | Raw value for 0 PSI                                                         |
| Range Max – Raw           | Raw value for max PSI                                                       |
| Current Raw               | Live raw reading                                                            |
| Range Zero – Units        | Engineering unit (PSI) corresponding to raw zero                           |
| Range Max – Units         | PSI at max raw value                                                        |
| Current Units             | Current calculated engineering units                                        |
| Voltage Range Calibration | Enter min/max voltage (e.g., 0–10V = 0–32767), press **Calibrate**          |
| Zero Calibration          | Enter or use **Set** button to store current raw value as zero              |
| High Calibration (not used)| Optional high point calibration (rarely used)                              |

---

## Workbench

If your system includes a workbench:

- Some IO (e.g., sensors or triggers) may appear under the **Workbench Page** as well as the **Inputs/Outputs Page**
- These are physically tied to the **workbench cabinet**, not the SMR main cabinet

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup31.png)
## OEM Settings / Troubleshooting

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup32.png)
---

### 1. Fluid Delivery Names

| Field             | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| PumpA / PumpB     | Default material side labels                                                |
| Rename Option     | Editable; updates all labels on the SMR HMI                                |
| Max Characters    | 8 characters                                                                |
| Note              | Should be renamed before system shipment                                    |

---

### 2. Factory Reset

- Unlock with **Lock/Unlock** icon  
- Press individual reset buttons to:
  - Reset Pump A settings
  - Reset Pump B settings
  - Reset OEM system defaults

#### B&R Connection Status

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup33.png)
| Label            | Meaning                                                                  |
|------------------|---------------------------------------------------------------------------|
| B&R: Pass        | Count increases continuously when comms are active                       |
| B&R: Fail        | Value > 0 = dropped/missing packets                                      |
| Status           | - Connected and OK <br> - Not Connected <br> - Connected but command error |

#### IO Tests
- **EStop test**: Press/release to verify signal seen by PLC

#### Remote System Connection (PLC Slave)

| Label            | Meaning                                                                 |
|------------------|--------------------------------------------------------------------------|
| PLC Slave: Pass  | Count increases during remote Modbus communication                      |
| PLC Slave: Fail  | Value > 0 = dropped/missing packets                                     |
| Clients          | Should be 1 when Portal is connected                                    |
| Indexes          | View Modbus values being exchanged with remote system                   |

#### Modbus Registers & Coils for Remote Access

**Registers**
- Recipe Index
- Error Index
- State Index
- Material Level L
- Material Level R

**Coils**
- Preload Enable
- Material Level Low L / R
- Material Level Empty L / R

> For full mapping, see: **SMR – Remote Modbus.docx**

## Weight Scales Communication

> GSE scale indicators are set up the same way as on Portal systems.

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup34.png)
---

### Scale Data Overview

| Field            | Description                                                                 |
|------------------|------------------------------------------------------------------------------|
| Rx Length        | Should always be 17 characters (received string length)                      |
| Weight Value     | Parsed numeric value of received weight string                               |
| Weight String    | 7-character parsed weight string                                              |
| Units String     | 3-character unit field (e.g., `"kg"`, `"lb"`, with leading space)            |
| Raw String       | Full unparsed string as received from the scale                              |

---

### Units Control

- Tap `kg` or `lb` radio buttons to send a **simulated keypress** to the scale
- Weight will update on:
  - Scale indicator
  - HMI screen

> ⚠️ If the system is a **Slave**, unit selection is disabled and follows the string received from the scale.

## CANopen Network Communication (Technosoft Drives)

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup35.png)
---

### SDO Test Messages

| Field                 | Description                                                                 |
|------------------------|----------------------------------------------------------------------------|
| Value (INT/UINT)       | Choose the appropriate numeric value type (some SDOs require one or the other) |
| Function Enable        | Must be checked to manually send SDO commands                               |
| Send                   | Sends a **write request** to the selected node                              |
| Receive                | Sends a **read request** and displays returned value in the Value field     |

> 📘 SDO Format details: See `Technosoft_CANopen_Manual.pdf`

---

### PDO Messages (Read-Only)

- Displays:
  - Status words
  - Encoder positions
  - Mode of operations
- Updated in real time from each Technosoft node

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup36.png)
---

### CAN Sniffer

| Mode                 | Logs...                                             |
|----------------------|-----------------------------------------------------|
| Tx/Rx Enabled        | All messages on CANopen network                     |
| Rx Enabled           | Only messages **from** Technosoft drives            |
| Tx Enabled           | Only messages **to** Technosoft drives              |
| Disabled             | No logging (recommended when not troubleshooting)   |

> ✅ Always switch to **Disabled** after troubleshooting to avoid data overhead

![SMR ‐ OEM Setup](https://github.com/Rwinne/Standards/blob/main/images/SMR_OEM_Setup37.png)
## Faults and Alarms

---

### Fault Bypass

| Field         | Description                                                                 |
|---------------|------------------------------------------------------------------------------|
| Fault Bypass  | Disables **all fault logic** in the system                                   |
| Usage Note    | For troubleshooting only — use with caution                                  |
| Auto Reset    | This setting is **automatically disabled on power cycle**                   |

---

### Status

- Displays current **active alarms** in the system
- Useful for identifying:
  - Over pressure
  - Torque faults
  - Timeout issues (preload, unload, refill)
  - Communication faults
---

## Notice

This document, including the information contained herein, is the property of **Precision Valve & Automation, Inc.**  
It is considered **confidential and proprietary information**.

It is delivered on the express condition that it not be used, disclosed, or reproduced in whole or in part,  
for any reason without prior written consent of **Precision Valve & Automation, Inc.**

---