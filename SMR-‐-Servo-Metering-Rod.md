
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

# Calibrating Transducers in OEM  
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

