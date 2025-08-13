# Diaphragm Pump Recirculation and Agitation
**Revision: B**
## Revision History

| REV LEVEL | REV DESCRIPTION                                             | DATE        | INITIALS |
|-----------|-------------------------------------------------------------|-------------|----------|
| A         | ORIGINAL MODULE FROM LIGH7444 A1752                         | N/A         | MT       |
| B         | OVERHAUL OF MODULE AND DOCUMENTATION           S            | 8/11/2025   | JBS      |

---

## Recirculation

<table style="width: 75%;">
  <tr>
    <th>Recirculation Return Valve</th>
    <th>Recirculation Bypass Valve</th>
    <th>Diaphragm Pump</th>
  </tr>
  <tr>
    <td><img src="Recirculation Return Valve.jpg" style="width: 100%;"/></td>
    <td><img src="Recirculation Bypass Valve.jpg" style="width: 100%;"/></td>
    <td><img src="Diaphragm Pump.jpg" style="width: 100%;"/></td>
  </tr>
    <td colspan="3" style="text-align: left; font-weight: bold;">Outputs</td>
  <tr>
    <td>
      <ul>
        <li><b><i>HIGH</i></b>: <code>OPEN</code></li>
        <li><b><i>LOW</i></b>: <code>CLOSED</code></li>
      </ul>
    </td>
    <td>
      <ul>
        <li><b><i>HIGH</i></b>: <code>RECIRC</code></li>
        <li><b><i>LOW</i></b>: <code>BYPASS</code></li>
      </ul>
    </td>
    <td>
      <ul>
        <li><b><i>HIGH</i></b>: <code>PUMP ON</code></li>
        <li><b><i>LOW</i></b>: <code>PUMP OFF</code></li>
      </ul>
    </td>
  </tr>
</table>

<!-- <div style="display: flex; gap: 10px;">
  <img src="Recirculation Return Valve.jpg" style="width: 20%; object-fit: contain;"/>
  <img src="Recirculation Bypass Valve.jpg" style="width: 20%; object-fit: contain;"/>
  <img src="Diaphragm Pump.jpg" style="width: 20%; object-fit: contain;"/>
</div>

#### Output
- ***HIGH***: `OPEN`
- ***LOW***: `CLOSED`

### Recirculation Bypass Valve

<div style="display: flex; gap: 10px;">
  <img src="Recirculation Bypass Valve.jpg" style="width: 20%; object-fit: contain;"/>
</div>

#### Output
- ***HIGH***: `RECIRC`
- ***LOW***: `BYPASS`

### Diaphragm Pump

<div style="display: flex; gap: 10px;">
  <img src="Diaphragm Pump.jpg" style="width: 20%; object-fit: contain;"/>
</div>

#### Output
- ***HIGH***: `PUMP ON`
- ***LOW***: `PUMP OFF`

---
-->

## Agitation

### Agitator Drive
[DURAPulse GS10 Documentation](https://cdn.automationdirect.com/static/manuals/gs10m/gs10usermanual.html)

#### Drive Output
- ***HIGH***: `AGITATE`
- ***LOW***: `OFF`

---

## Manual Mode

- Includes controls for 'Recirc. & Agitation'
-- 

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

## Portal Systems

### Manual Mode
- Test1

### Setup Mode
- Test2
