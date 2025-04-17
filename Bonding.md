
# PVA Bonding Machine Guide 2.0

**Confidential – Property of Precision Valve & Automation, Inc.**  
**Compiled and Reorganized: April 11, 2025**

---

## Version History

| Date         | Author        | Notes                                                                 |
|--------------|---------------|------------------------------------------------------------------------|
| 12/05/2023   | Liam McMahan  | First Draft                                                            |
| 02/16/2024   | Liam McMahan  | Post HRMN7252 Turnover — Second Draft                                 |
| 04/11/2025   | Ryan Winne    | Full consolidation of all bonding documentation. Glossary merged.     |
| 04/30–05/01  |               | Updates from Training in Lab                                          |

---

## Purpose & Use

This guide provides a comprehensive, fully consolidated reference for all bonding-related setup, programming, inspection, and calibration procedures.

Includes:

- Setup Plugins and Calibration Tools
- Laser profiling logic for substrates and components
- Vision inspection and fiducial alignment
- Path template programming structure
- Final placement & bonding logic
- A merged and alphabetized Glossary
- Flags for contradictory info or areas needing clarification

This document is intended to be read linearly for onboarding new programmers and used as a searchable reference for experienced users.

---

## Machine Setup & Required Tools

### Required Hardware & Tools

- Flat datum plate (ideally with center divot)
- Ball-bearing dial indicator tips
- Dial indicator extension rods
- Calibration spike (verify with calipers)
- Height tools (probe/indicator and holder)
- Vacuum hoses for datum and pick tools
- IR Cameras (Top and Bottom)
- Laser sensors (typically one for substrate, one for display)

*Placeholder: Insert image showing gantry layout and calibration tools kit*

---

## Manual Mode Best Practices

- Lower conveyor lifts when using pallets in Manual Mode.
- Never assign a purge button to the pick tool.
- Use toggle buttons in the UI to activate vacuum lines (Datum, Pick).

**Camera Guidance:**

- IR1 (Top) = Substrate  
- IR2 (Bottom) = Component

---

## Safety Reminders

- Ensure Z-brake is enabled (prevents unexpected head drops).
- Use slow speeds for all Bond Wizard and setup plugin moves.
- Hover near E-stop on first run of Bond Wizard.
- Always verify part alignment before Auto Cycle.

## Calibration & Setup Plugins

### Overview

Before bonding logic can be used, the machine must be calibrated using a series of Setup Plugins. These establish alignment between the height tools, pick tools, and physical datums.

---

### Setup Plugin Order (No Parts Present)

1. **Height Tool to Datum**  
   - Teaches dial indicator probe to flat datum plate.  
   - Sets the reference Z height.

2. **PickPlace to Height Tool**  
   - Lowers pick tool onto the dial indicator.  
   - Establishes Z offset from tool to reference.

3. **Height Tool to Plunger** *(if applicable)*  
   - Connects the bonding tool height with the calibrated reference.

4. **Bond Wizard**  
   - Finalizes bonding offsets using calibration spike.  
   - Sets tool offset variables and limits.

5. **Center of Rotation** *(only after a successful pickup)*  
   - Uses vision and math to determine the tool’s true rotational center.

*Placeholder: Insert flow diagram of plugin sequence*

---

## Spike Limit Notes (Bond Wizard)

- Update the `SPIKELIM` value before using Bond Wizard.
- Confirm spike length using calipers before proceeding.
- Always run at reduced speed.
- Be ready to cancel if spike height fails.

## Laser Setup (Manual Mode & Auto Cycle)

Bonding machines typically have two lasers:

- One for **substrate measurement** (glass on datum)
- One for **component measurement** (display on pick tool)

Both lasers are used in Manual Mode for calibration and in Auto Cycle for real-time verification and height correction.

---

## Manual Mode Laser Functions

### Set Glass (Substrate)

- Moves to fixed X/Y above the datum.
- Lowers until the **substrate laser** reads 38 mm.
- Saves:
  - `LASZREF1` → Z position
  - `LAS_HGT1` → laser reading

### Check Glass

- Returns to `LASZREF1` position.
- Compares current reading to `LAS_HGT1`.
- Calculates:  
  `LAS_OFF[1]` = glass thickness offset

---

### Set Pick Head (Component)

- Lowers pick tool until **component laser** reads 35 mm.
- Saves:
  - `LASZREF2` → Z position
  - `LAS_HGT2` → laser reading

### Check Pick Head

- Moves to `LASZREF2 - 25 mm`
- Lowers slowly, reads current laser
- Calculates:  
  `LAS_OFF[2] = (_TPZ - LASZREF2) + ((cTEMLAS - LAS_HGT2) * 200)`

## Auto Cycle Behavior

### Substrate Laser Logic (`#GET_HGT`)

- Moves to datum laser position and `Z = LASZREF1`
- Calculates:
LAS_OFF[1] = (cTEMLAS - LAS_HGT1) * 200

- Compares against `SUB_ZHGT` if deviation check is enabled

---

### Component Laser Logic (`JS#GET_SCR`)

- Moves to:
Z = LASZREF2 - ABS(CMP_ZHGT * 200)

- Takes a new laser reading
- Calculates:
LAS_OFF[2] = (_TPZ - LASZREF2) + ((cTEMLAS - LAS_HGT2) * 200)

- Compares against `CMP_ZHGT` if enabled

*Placeholder: Insert diagram showing laser read points on glass and component*

## Vision System & Fiducial Inspection

### Camera Overview

| Camera       | Purpose              | Lighting  |
|--------------|----------------------|-----------|
| Top (IR1)    | Substrate (glass)    | LIGHT = 1 |
| Bottom (IR2) | Component (display)  | LIGHT = 2 |

---

## Manual Mode Inspection Steps

1. Select camera from dropdown
2. Turn on correct IR light
3. Choose inspection from list
4. Move to fiducial and click **Test**
5. View overlay and confirm match
6. Click **Live** again to refresh image

*Placeholder: Screenshot of manual mode inspection panel*

## Path Programming: Fiducial Routine

### Set Inspection Variables

- `VIS_PROG` → Vision program index (starts at 0)
- `LIGHT` → 1 (Top) or 2 (Bottom)
- `VIS_OP` → 0 = First, 1 = Second
- `PICKED` → 1 = Component, 0 = Substrate

### Execute

```dmc
JS#INSPCT0   // Load inspection config
JS#INSPCT1   // Run inspection 1 & 2
JS#INSPCT2   // (Optional) Run inspection 3

Skew Logic & Corrected Space
Component (FID C & D)
FID C (rear-left) is manually taught

FID D is auto-positioned using CMP_LNX and CMP_WDY

Skew = angle between nominal line (X1,Y1 → X3,Y3) and actual vision points

Substrate (FID A & B)
Same logic applies using SUB_LNX and SUB_WDY

Enter Corrected Space
dmc
Copy
Edit
JS#SKEW_XY   // Enters corrected XY space
Exit Corrected Space
dmc
Copy
Edit
JS#SK_CLR    // Return to native coordinates


## Path Programming & Template Logic

This section defines how bonding paths are structured using predefined routines and custom logic.  
All routines are modular, using variable-based control and plugin subroutines.

---

## Recommended Path Sequence

```dmc
JS#RMV_ZOF        // Clear any Z offsets
JS#GET_HGT        // Substrate laser check
JS#CHK_PNP        // Verify vacuum/grip
JS#PICK           // Pick component
JS#INSPCT0/1/2    // Component fiducial inspection
JS#GET_SCR        // Component laser check
JS#RST_PNT        // Reset height profiling

// Profile points (with MOVE, DWELL, JS#GET_PNT)
JS#CLC_HGT(1)     // Calculate dot wait time from GET_SCR reference

JS#INSPCT0/1/2    // Substrate fiducial inspection
JS#ADD_SUB        // Add substrate Z offset
JS#ADD_DZ         // Add dispense valve offset

// Dispense pattern (lines + dots)
JS#RMV_ZOF        // Clear Z offset
JS#ADD_CMP        // Add component Z offset

// Underside dispense
JS#PLACE          // Final placement (uses BOND_NUM)

// Optional dwell or move for visual inspection

