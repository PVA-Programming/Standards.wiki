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
