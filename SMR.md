#Ready Mode  
**PVA Tech Note**  
**Servo Metering Rod (SMR) – Ready Mode**  

---

## Ready Mode – Standalone System Screen
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode1.png)
1. **Supply / Status**  
   - Shows status of each side’s material supply.  
   - Press to switch to Status Tab.

2. **Dispense**  
   - Shows status of each side’s dispense pump.

3. **Rate**  
   - Displays current recipe’s dispense rate (ml/min) for each pump, if applicable.

4. **Shot Time (sec)**  
   - Displays current recipe’s shot time if in Timed Shot mode.

5. **Mixer Speed (rpm)**  
   - Displays dynamic mixer speed from current recipe, if applicable.

6. **Pump Status Message**  
   - Current status message of each pump.

7. **Recipe**  
   - Displays current recipe index and name.

8. **Dispense Valve Pressure (psi)**  
   - Current pressure at the dispense point / valve.

9. **Exit**  
   - Press to exit Ready Mode and return to the Home Screen.

10. **Dispense**  
   - Press to trigger a dispense using the current recipe’s settings.  
     - **Continuous**: Hold to dispense.  
     - **Timed Shot**: Press and release to trigger the shot.

---

## Ready Mode – Integrated System Screen
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode2.png)
1. **Supply / Status**  
   - Shows each side’s supply status.  
   - Press to switch to Status Tab:  
     - Pump status message  
     - Refill button for Servo Piston Pump  
     - Back button to return to Supply tab

2. **Remote Output Status**  
   - **Ready**: Signals the system is ready to dispense  
   - **Cycle Complete**: Signals dispense has completed

3. **Remote Input Status**  
   - **Remote Start**: Starts dispense  
   - **Remote Refill**: Triggers refill for Servo Piston Pumps

---

## Ready Mode – SMR Pump
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode3.png)
1. **Servo Metering Rod**  
   - Shows remaining material amount (calculated using OEM settings and encoder position)  
   - Shows process pressure inside pumps

---

## Ready Mode – Pail Pump Supply
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode4.png)
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode5.png)

1. **Material Weight Scale**  
   - Displays remaining weight and supply pressure

2. **Digital Low Level**  
   - Shows material OK/Low status via proximity sensor  
   - Displays supply pressure

---

## Ready Mode – Tank Supply
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode6.png)
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode7.png)
1. **Material Weight Scale**  
   - Displays remaining weight and supply pressure

2. **Digital Low Level**  
   - Shows material OK/Low based on float sensor  
   - Displays supply pressure

---

## Ready Mode – Cartridge Supply
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode8.png)
1. **Digital Low Level Only**  
   - Shows material OK/Empty via proximity sensor  
   - Displays material pressure  
   - Shows status of color sensor

---

## Ready Mode – Workbench
![SMR ReadyMode](https://github.com/Rwinne/Standards/blob/main/images/SMR_ReadyMode9.png)
1. **Workbench Recipe**  
   - Currently loaded recipe

2. **Dispense Recipe**  
   - The dispense shot used at current position

3. **Workbench Status Message**  
   - Displays current status

4. **Balance Arm LEDs**  
   - Red LED  
   - Green LED

5. **Reset Workbench Recipe**  
   - Resets recipe to position 1

6. **Target Position Tracker**  
   - Difference between arm’s current and target position

7. **Position**  
   - Shows position of next dispense shot

---

## Ready Mode – Notes

1. **Initial Refill**  
   - Upon entering Ready Mode, both pumps will refill to their Refill Target.

2. **Preload Behavior**  
   - If Preload is enabled and pressure is too low before a dispense, pumps will preload.  
   - In Integrated systems, preload completion is signaled via remote I/O.  
   - If pressure is too high after dispense/refill, pumps will unload.

3. **Material Empty During Dispense**  
   - **Standalone SMR**: Rods will stop dispensing. Once the user stops the dispense request (touchscreen, trigger, etc.), the system will detect refill level and refill automatically.  
   - **Integrated SMR**: Triggers a Rod Empty Fault. Remote system must stop the dispense signal so SMR can refill upon re-entering Ready Mode.

4. **Integrated System – Remote I/O Summary**  
   - **Output – Ready**  
     - ON when system is ready  
     - OFF when Remote Start is received  
     - Back ON once Preload is complete  
   - **Output – Cycle Complete**  
     - Turns ON for 0.5 seconds when dispense or refill completes  
   - **Input – Remote Start**  
     - Triggers dispense  
   - **Input – Remote Refill**  
     - Triggers refill routine (must be enabled in Setup Mode recipe)

---

# Manual Mode

---

## Dispense Screen
![Dispense Screen](https://github.com/Rwinne/Standards/blob/main/images/DispenseScreen1.png)

1. **Dispense Rate**  
   a. Dispense rates for each pump.

2. **Pump Status Message**  
   a. Current status of each pump side.

3. **Dispense Type**  
   a. Continuous – Continuous Shot mode.  
   b. Timed – Timed Shot mode.  
   *Note: Timed shot cannot be used with remote control enabled. The machine will default to continuous shots.*

4. **Last Shot Timer**  
   a. Shows length of previous dispense.

5. **Timed Shot Timer**  
   a. Press to set timed shot length.

6. **Dispense Button**  
   a. Press to start dispensing with enabled pumps.  
   *Note: Disabled when remote control is enabled.*

7. **Remote Control Disable**  
   a. Allows remote system control via digital IO.  
   *Note: Only appears if Dispense Type is set to Integrated in OEM.*

---

## Pump Tab
![Pump Screen](https://github.com/Rwinne/Standards/blob/main/images/PumpTab.png)
1. **Pump Enable**  
   a. Check to enable pump for dispense.

2. **K-Factor**  
   a. Final dispense speed is multiplied by K-Factor.  
   b. Default: 1.000  
   *Note 1: Too high K-Factor may exceed max motor speed.*  
   *Note 2: Manual Mode only.*

3. **Torque**  
   a. Shows each drive's torque (amps).

---

## Pressure Tab
![Pressure Screen](https://github.com/Rwinne/Standards/blob/main/images/PressureTab.png)
1. **Process Pressure**  
   a. Current material pressure at process transducer.

2. **Supply Pressure**  
   a. Air pressure to Tank/Pail Pump/Cartridge Supply.

3. **Preload Enable**  
   a. Enables preload/unload routines.  
   i. Preload: Builds pressure if below target before dispensing.  
   ii. Unload: Relieves excess pressure when idle.

4. **Preload Target Pressure**  
   a. Target pressure before dispensing.

5. **Minimum Refill Pressure**  
   a. Minimum pressure required during refill.

6. **Refill Target Pressure**  
   a. Target pressure to close refill valve.

---

## Level Tab (Digital Supply Sensors)
![Level Tab](https://github.com/Rwinne/Standards/blob/main/images/LevelTabDigital.png)
1. **Pump Level**  
   a. Material remaining before refill is required.

2. **Supply Level**  
   a. Supply status:  
   - Tank: Low Level Float  
   - Pail Pump: Low Level Prox  
   - Cartridge: Low Level Sensor

---

## Level Tab (Non-Digital Sensors)
![Level Tab](https://github.com/Rwinne/Standards/blob/main/images/LevelTabNonDigital.png)
1. **Pump Level**  
   a. Material remaining before refill is required.

2. **Supply Level**  
   a. Based on Material Weight Scale.

3. **Refill Target**  
   a. Target level for refill routine.

4. **Refill Rate**  
   a. Initial refill speed. Adjusts based on pressure.

5. **Pump Refill**  
   a. Triggers refill.  
   *Note: Pump Level must be below Refill Target.  
   *Note: Process Pressure must be above minimum.*

---

## Material Screen – General

1. **Material Supply Functions**  
   a. View levels, degas, agitation, set pressure.  
   b. Operator/Technician login access.

---

## Material Screen – Tanks
![Material Screen](https://github.com/Rwinne/Standards/blob/main/images/MaterialScreenTanks.png)
1. **Pump Status Message**  
   a. Current pump side status.

2. **Target Supply Pressure**  
   a. Set pressure. *OEM-dependent*

3. **Vacuum Degas Functions**  
   - Pressure/Degas/None modes  
   - Agitator toggle  
   - Timer  
   - Start/Stop routine

4. **Tank with Weight Scale**  
   a. Shows weight and pressure.

5. **Tank with Low Level Float**  
   a. Sensor and pressure status.

---

## Material Screen – Pail Pumps
![Material Screen](https://github.com/Rwinne/Standards/blob/main/images/MaterialScreenPailPumps.png)
1. **Pump Status Message**

2. **Target Supply Pressure**

3. **Weight Scale**

4. **Low Level Prox Sensor**

---

## Material Screen – Servo Cartridges
![Material Screen](https://github.com/Rwinne/Standards/blob/main/images/MaterialScreenCartridge.png)
1. **Pump Status Message**

2. **Unload / Load**  
   a. For cartridge replacement.

3. **Bleed**  
   a. Bleeds air from cartridge. *Valve must be manually opened.*

4. **Cartridge Status**  
   - Level  
   - Low/Empty sensors  
   - Cartridge Pressure  
   - Color Sensor status

---

## Material Screen – Pneumatic Cartridges
![Material Screen](https://github.com/Rwinne/Standards/blob/main/images/MaterialScreenPneumaticCartridge.png)
Same as Servo Cartridges with **Retract** and **Extend** instead of Load/Unload.

---

## IO Screen – Local
![IO Screen](https://github.com/Rwinne/Standards/blob/main/images/IOScreenLocal.png)
1. **Outputs** – Digital output statuses  
2. **Inputs** – Digital input statuses

---

## IO Screen – Pump Specific IO
![IO Screen](https://github.com/Rwinne/Standards/blob/main/images/IOScreenPump.png)
1. **Outputs**  
   a. Based on Supply type  
   b. Tank: Agitator, Degas Valve, Vent Valve

2. **Inputs**  
   a. Based on Supply type  
   b. Tank/Pail/Cartridge Low Level Sensors

---

## IO Screen – Remote IO
![IO Screen](https://github.com/Rwinne/Standards/blob/main/images/IOScreenRemote.png)
1. **Remote Outputs**  
   - Ready  
   - Cycle Complete  
   - No Error

2. **Remote Inputs**  
   - Remote Cycle Start  
   - Remote Refill  
   - Remote Ready

*More info: See “SMR – Remote IO” documentation*

---

## IO Screen – Workbench IO
![IO Screen](https://github.com/Rwinne/Standards/blob/main/images/IOScreenWorkbench.png)
1. **Outputs**  
   - Valve  
   - Red LED  
   - Green LED

2. **Inputs**  
   - EStop  
   - Hand Trigger  
   - Foot Pedal  
   - Trigger In Holster

---

## Valve Screen
![Valve Screen](https://github.com/Rwinne/Standards/blob/main/images/Valve.png)
1. **Valve Toggle**  
   a. Manual valve open/close

2. **Atom Air Toggle**

3. **Atom Air Delay**

4. **Dynamic Mixer**

5. **Mixer Speed**

6. **Dispense Delay**

7. **Refill Valve Toggle**  
   *Note: In pressurized systems, opens rod pressure when toggled on.*

---

# Calibrating Transducers
**Author:** Liam McMahan  
**Date:** 03/26/25  

---

## The Transducers Themselves

- Ensure that **both transducers have no air or material pressure** on them.
- **"Zero out" each transducer** using a small handheld magnet:
  - Look for a **small circle marked** on each transducer.
  - Place the magnet on this spot, **hold for 2 seconds**, then **drag slowly away** down the length of the transducer.
![Transducer](https://github.com/Rwinne/Standards/blob/main/images/Transducer.png)
- The **raw counts on the HMI screen should return to 0** (or close to it).
  - These values may flicker around zero — this is **normal behavior** for these transducers.

---

## In OEM → Pumps

- **Set Max Pressure (psi):**
  - This is the **maximum pressure the transducer is built to read**.
![Transducer](https://github.com/Rwinne/Standards/blob/main/images/Transducer1.png)
  - **Note:** This is a **hardware-defined value** that we configure in software.
  - The correct value will be **labeled on the transducer itself**.
![Transducer Page](https://github.com/Rwinne/Standards/blob/main/images/TransducerPage1.png)
## In OEM → IO → Analog → Calibration

### Step 1: Set Voltage Range and Begin Calibration

- Set the voltage range (typically **0–10V** on our machines).
- Press **"Calibrate"**.

### Step 2: (Optional) Adjust Raw Zero Point

- If your raw counts **linger around a non-zero value**, follow these steps:
  - Press **"Set"** under the **"Zero"** section.
    - This will capture the **current raw reading** as the value that represents **0 PSI**.
  - Alternatively, type in a specific value manually if needed.
  - Press **"Calibrate"** again to apply this adjustment to the **PSI scaling**.

### Step 3: Verify PSI Reading

- Check the **“Current Units”** box to confirm that the PSI reading is accurate.
- If the reading is off:
  - Contact **Programming** for software-related issues.
  - Contact **Debug** for hardware-related support.
![Transducer Page](https://github.com/Rwinne/Standards/blob/main/images/TransducerPage2.png)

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

This document, including the information contained herein, is the property of Precision Valve & Automation, Inc. and is considered confidential and proprietary information. It is delivered on the express condition that it not be used, disclosed, or reproduced in whole or in part, for any reason without prior written consent of Precision Valve & Automation, Inc.
