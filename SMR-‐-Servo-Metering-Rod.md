
# 🧪 PVA Tech Note: Servo Metering Rod (SMR) – Manual Mode

---

## 🖥️ Dispense Screen
![Manual Mode Dispense Screen](Standards/images/DispenseScreen1.png "Dispense Screen - Manual Mode Interface")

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

## 🔧 Pump Tab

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

## 🔩 Pressure Tab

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

## 🧪 Level Tab (Digital Supply Sensors)

1. **Pump Level**  
   a. Material remaining before refill is required.

2. **Supply Level**  
   a. Supply status:  
   - Tank: Low Level Float  
   - Pail Pump: Low Level Prox  
   - Cartridge: Low Level Sensor

---

## 🧪 Level Tab (Non-Digital Sensors)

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

## 🧯 Material Screen – General

1. **Material Supply Functions**  
   a. View levels, degas, agitation, set pressure.  
   b. Operator/Technician login access.

---

## 🧯 Material Screen – Tanks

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

## 🧯 Material Screen – Pail Pumps

1. **Pump Status Message**

2. **Target Supply Pressure**

3. **Weight Scale**

4. **Low Level Prox Sensor**

---

## 🧯 Material Screen – Servo Cartridges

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

## 🧯 Material Screen – Pneumatic Cartridges

Same as Servo Cartridges with **Retract** and **Extend** instead of Load/Unload.

---

## 🧰 IO Screen – Local

1. **Outputs** – Digital output statuses  
2. **Inputs** – Digital input statuses

---

## 🧰 IO Screen – Pump Specific IO

1. **Outputs**  
   a. Based on Supply type  
   b. Tank: Agitator, Degas Valve, Vent Valve

2. **Inputs**  
   a. Based on Supply type  
   b. Tank/Pail/Cartridge Low Level Sensors

---

## 🧰 IO Screen – Remote IO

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

## 🧰 IO Screen – Workbench IO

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

## 💨 Valve Screen

1. **Valve Toggle**  
   a. Manual valve open/close

2. **Atom Air Toggle**

3. **Atom Air Delay**

4. **Dynamic Mixer**

5. **Mixer Speed**

6. **Dispense Delay**

7. **Refill Valve Toggle**  
   *Note: In pressurized systems, opens rod pressure when toggled on.*
