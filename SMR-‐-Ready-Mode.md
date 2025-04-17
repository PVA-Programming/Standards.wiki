# SMR – Ready Mode  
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

## Notice

This document, including the information contained herein, is the property of Precision Valve & Automation, Inc. and is considered confidential and proprietary information. It is delivered on the express condition that it not be used, disclosed, or reproduced in whole or in part, for any reason without prior written consent of Precision Valve & Automation, Inc.
