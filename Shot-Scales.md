# Shot Scale Setup Guide

This guide provides setup information for two supported shot scale models used in our system: **WZB254-N** and **WZB1403-N**.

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

This process introduces the following settings:

- **E-P Starting Pressure** (set in SetupTree)  
  - If no known good starting pressure exists, the system will use this default value.  
  - If prior AutoCycle calibrations have been completed, the system will use the last known good pressure.

- **SVX Starting Auger Speed** (set in SetupTree)  
  - If no known good starting speed exists, the system will use this default value.  
  - If prior AutoCycle calibrations have been completed, the system will use the last known good speed.

---

## 2. Adjustment Process

### 2.1 Initial Adjustment

- The system uses a predetermined percentage (from SetupTree) to increase or decrease the pressure/speed:
  - **Below target weight:** Increase value by a percentage of the current.
  - **Above target weight:** Decrease value by a percentage of the current.

### 2.2 Crossover Handling

- If the shot weight crosses over the target range (e.g., from below to above or vice versa), the system will:
  - Reduce the adjustment percentage by **80%**
  - This helps improve precision and reduce overshooting.

### 2.3 Iteration and Stabilization

- The system continues adjusting until the shot weight is within the allowed deviation from the target.
- Once stabilized, the system:
  - Logs the final value as the new baseline.
  - Records the stabilized weight and relevant settings for traceability.

---

## 3. Key Features

### 3.1 User-Configurable Settings

- **Shot Weight Target** – Desired shot weight  
- **Allowed Deviation** – Tolerance range (percentage of the target)  
- **Starting Value** – Initial value if no calibration history exists

### 3.2 Automatic Adjustment

- Pressure/speed is adjusted dynamically based on shot weight feedback.

### 3.3 Crossover Sensitivity

- Adjustment intensity is reduced after detecting weight crossovers, improving stability and reducing oscillation.

---

## 4. System Behavior

1. **Entering AutoCycle / Periodic Check (if enabled):**
   - Use the last known good pressure/speed if available.
   - If not, default to the configured starting pressure/speed.

2. **Shot Execution:**
   - A test shot is run, and the weight is recorded.

3. **Weight Analysis:**
   - The shot weight is compared to the target range (defined by Shot Weight Target and Allowed Deviation).

4. **Adjustment (if out of range):**
   - Adjusts value based on whether the weight is too low or too high.
   - If a crossover is detected, reduce the adjustment percentage by 80%.

5. **Repeat Until Stabilization:**
   - Repeat steps 2–4 until the weight stabilizes within the target range.

6. **Finalize:**
   - Log the stabilized pressure/speed, shot weight, and all system settings.
   - Save the final pressure/speed as the new baseline for future AutoCycle runs.
