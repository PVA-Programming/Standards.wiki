# Shot Scale Setup Guide

This guide provides setup information for two supported shot scale models used in our system and outlines how to use shot feedback for automatic correction of pressure or speed.

---

## Supported Models & Specifications

| Model        | Portal Range | Capacity | Readability | Preload Range (with Reduction) |
|--------------|--------------|----------|-------------|-------------------------------|
| WZB254-N     | 0–245 g      | 250 g    | 0.1 mg      | 0–50 g                        |
| WZB1403-N    | 0–1395 g     | 1400 g   | 1 mg        | 0–100 g                       |

---

# Auto Adjustment Using Shot Scale Feedback

Shot Scale feedback can be used to provide auto-adjustment in two ways:
1. Adjusting **material pressure**
2. Adjusting **dispense speed**

---

## 1. Purpose

This section defines the process the Programming Team will implement to use feedback from the Shot Scale system to adjust the amount of material being dispensed.

This process introduces the following configurable settings:

- **E-P Starting Pressure** (set in SetupTree)  
  - Used as the default starting value if no known good pressure exists.  
  - If prior AutoCycle calibrations exist, the last successful pressure is reused.

- **SVX Starting Auger Speed** (set in SetupTree)  
  - Used as the default if no known good value exists.  
  - Updated after successful calibration cycles.

---

## 2. Adjustment Process

### 2.1 Initial Adjustment

- A predetermined percentage (from SetupTree) is used to adjust the pressure/speed:
  - **Below target weight** → Increase the current value
  - **Above target weight** → Decrease the current value

### 2.2 Crossover Handling

- If the shot weight **crosses over** the target range from below to above (or vice versa), the system:
  - Reduces the adjustment percentage by **80%**
  - This prevents oscillations and increases precision

### 2.3 Iteration and Stabilization

- Adjustments continue until the shot weight falls within the allowed tolerance.
- Upon stabilization:
  - The system logs the final value as the **new baseline**
  - Traceability data is stored (final weight, settings, etc.)

---

## 3. Key Features

### 3.1 User-Configurable Settings

- **Shot Weight Target** – Desired shot weight  
- **Allowed Deviation** – Acceptable tolerance range  
- **Starting Value** – Default if no calibration history exists  
- **Adjustment Step Amount** – % change applied after an out-of-range result  
- **Adjustment Band** – Maximum total percentage adjustment allowed in one direction

### 3.2 Automatic Adjustment

- The system uses shot feedback to dynamically tune pressure or speed

### 3.3 Crossover Sensitivity

- Dramatically reduces step size after a crossover to avoid overcorrection

---

## 4. System Behavior

1. **Entering AutoCycle or Periodic Check:**
   - Use the last successful calibration value, if available
   - Otherwise, use the SetupTree default value

2. **Shot Execution:**
   - Perform a test shot and record the weight

3. **Weight Analysis:**
   - Compare to target weight ± allowed deviation

4. **Adjustment:**
   - Adjust pressure/speed based on deviation
   - If a crossover occurred, reduce adjustment by 80%

5. **Repeat Until Stabilized:**
   - Continue testing and adjusting until within tolerance

6. **Finalize:**
   - Log final weight and system settings
   - Save adjusted pressure/speed as new baseline

---

## 5. E/P Regulator Settings & Manual Mode

### 5.1 SetupTree Parameters

| Setting                        | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **E/P Air Pressure SetPoint** | Initial pressure used when starting Auto Shot Correction for the first time |
| **E/P Air Pressure Timeout**  | Time allowed for pressure to reach target                                   |
| **E/P Pressure Adjust Enabled** | Enables or disables auto shot correction for this valve                     |
| **Pressure Adjust Step Amount** | % of starting pressure to adjust when out of tolerance                      |
| **Pressure Adjust Tolerance** | ± range around target weight considered acceptable                          |
| **Pressure Adjust Band**      | Maximum total adjustment allowed (in one direction)                         |

### 5.2 Manual Mode Process

1. In the **E/P Air tab**, enter a **Setpoint** pressure value
2. In the **Shot Scale tab**, execute a shot
3. Repeat this process until a satisfactory starting pressure is found
4. Once established:
   - Enter the pressure into the **Setpoint** field
   - Click **Apply to Auto** to save it to SetupTree as the default `E/P Air Pressure SetPoint`

---

### 5.3 Auto Shot Correction Logic

When AutoCycle is run for the first time:

- It uses the `E/P Air Pressure SetPoint` as the initial reservoir pressure  
- If the shot weight is out of tolerance, the system adjusts pressure by the `Pressure Adjust Step Amount`  
- This repeats until:
  - A shot falls within tolerance  
  - Or the pressure adjustment hits the `Pressure Adjust Band` limit  
- The successful pressure is saved and reused for future AutoCycles

#### Example:

- **Initial Pressure**: 10 psi  
- **Target Weight**: 2.0 g  
- **Tolerance**: ±0.25 g  
- **Step Amount**: 5%  
- **First Shot**: 1.6 g (under target)  
- → Increase pressure by 5% of 10 psi = 0.5 psi → next shot at 10.5 psi

---
![Shot Scale - Picture 1](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture1.png?raw=true)
![Shot Scale - Picture 3](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture3.png?raw=true)
![Shot Scale - Picture 4](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture4.png?raw=true)
![Shot Scale - Picture 5](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture5.png?raw=true)

