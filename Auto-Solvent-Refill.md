# AUTO PURGE SOLVENT  
**Revision: C**
## Revision History

| REV LEVEL | REV DESCRIPTION                                             | DATE        | INITIALS |
|-----------|-------------------------------------------------------------|-------------|----------|
| A         | ORIGINAL RELEASE                                            | 2/6/2024    | JMM      |
| B         | UPDATED INFO, ADDING CLARITY TO SYSTEM FUNCTIONALITY        | 12/10/2024  | JMM      |
| C         | UPDATED BOTTLE SENSOR PHOTO, CHANGED BOTTLE SENSOR TO H/L  | 4/17/2025   | JMM      |

---
## Sensor Logic & Specifications

### Bottle Sensor (PNP NO/NC)  
[IFM KI6000 Datasheet](https://www.ifm.com/us/en/product/KI6000)

- **HIGH**: `EMPTY`  
- **LOW**: `'FULL'` → **ERROR**

### Sensor Dial Configuration

- **Dial 1 (Top):** Sensitivity  
- **Dial 2 (Bottom):** NO/NC → Should be set to **NC**

![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill1.JPG)
![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill2.JPG)
---

### Cup Sensor (PNP NO)  
[IFM KF5001 Datasheet](https://www.ifm.com/us/en/product/KF5001)

- **OFF**: `EMPTY`  
- **ON**: `'OVERFLOW'` → **ERROR**

### Cup Sensor Configuration

- **Dial :** Sensitivity  
![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill3.JPG)
![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill4.JPG)
---

## Manual Mode

- Toggle button for electronic solenoid control (manual toggle of solvent fill)

---

## Auto Mode

- Adjustable time field (0.1s – 15s) to run timed solvent flush  
- Set default value to 1s? (if applicable)  
- Perform timed fill after valves purge  
- Add delay to both sensor triggers  
  - i.e., if sensor is tripped for >1s, trigger an error

---

## Error Checking

### Bottle Sensor
- Check status before purge cycle is run  
- Check status before dispense program is run  
- If sensor is tripped, **STOP** and trigger **ERROR**

### Cup Overflow Sensor
- Check status before purge cycle is run  
- Check status before dispense program is run  
- If sensor is tripped, **STOP** and trigger **ERROR**

---

## Actions Upon Error

### Bottle Full Error  
**Message:** "Solvent reservoir full. Remove drain bottle and empty."

- Ensure electronic solenoid is turned **OFF** (no flow)  
- Once bottle is emptied by user:
  - Retest sensor by clicking **OK**
  - If not tripped, return to normal machine functionality

---

### Cup Sensor Error  
**Message:** "Suspected overflow/obstruction in drain line detected. Check and clean purge cups as required."

- Ensure electronic solenoid is turned **OFF** (no flow)  
- Once cups are cleaned or checked:
  - Retest sensor by clicking **OK**
  - If not tripped, return to normal machine functionality