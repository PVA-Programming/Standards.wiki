# Diaphragm Pump Recirculation and Agitation

## Revision History

| REV LEVEL | REV DESCRIPTION                                             | DATE        | INITIALS |
|-----------|-------------------------------------------------------------|-------------|----------|
| -         | DIAPHRAGM PUMP RECIRC AND AGITATION FROM LIGH7444 A1752     | N/A         | N/A      |
| A         | DOCUMENTATION OF FINAL CODE MODULE USED ON USCI7874 W8205   | 8/11/2025   | JBS      |

---

## Programming Notes

### Manual Mode

Standalone controls for 'Recirc. and Agitation':

- Single-press button to begin a [recirc. and agitation operation](#recirc-and-agitation-operation)
  - Displays message `Enable recirculation in Setup to manually recirculate.` if disabled in Setup
- Adjustable duration field (0.1 min. - 300 min.) for running timed recirc.
- Toggle button for enabling/disabling the agitator
- Single-press 'Apply to Auto' button that applies duration and agitator settings to Auto Mode
  - Displays message `Recirculation Duration Saved to Setup Tree!` when clicked

### Auto and Cycle-Stop Modes

Leaving the equipment idle in these modes results in a [recirc. and agitation operation](#recirc-and-agitation-operation) dependent on [global settings](#recirc-and-agitation-global-settings).

### Detailed information is available on the [Programming Standards Wiki](https://github.com/PVA-Programming/Standards/wiki/Diaphragm-Pump-Recirc.-and-Agitation)

---

## Recirculation Components

<!--
| Recirculation Return Valve       | Recirculation Bypass Valve       | Diaphragm Pump                   |
|----------------------------------|----------------------------------|----------------------------------|
| ![Recirculation Return Valve](https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Recirculation%20Return%20Valve.jpg?raw=true) | ![Recirculation Bypass Valve](https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Recirculation%20Bypass%20Valve.jpg?raw=true) | ![Diaphragm Pump](https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Diaphragm%20Pump.jpg?raw=true)
| Outputs                          |
| ***HIGH***: `OPEN`               | ***HIGH***: `RECIRC`             | ***HIGH***: `PUMP ON`            |
| ***LOW***: `CLOSED`              | ***LOW***: `BYPASS`              | ***LOW***: `PUMP OFF`            |
-->

<table style="width: 50%;">
  <tr>
    <th style="font-size: 1.2em;">Recirculation Return Valve</th>
    <th style="font-size: 1.2em;">Recirculation Bypass Valve</th>
    <th style="font-size: 1.2em;">Diaphragm Pump</th>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Recirculation%20Return%20Valve.jpg?raw=true" alt="Recirculation Return Valve" style="width: 100%;"/>
    </td>
    <td>
      <img src="https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Recirculation%20Bypass%20Valve.jpg?raw=true" alt="Recirculation Bypass Valve" style="width: 100%;"/>
    </td>
    <td>
      <img src="https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Diaphragm%20Pump.jpg?raw=true" alt="Diaphragm Pump" style="width: 100%;"/>
    </td>
  </tr>
    <td colspan="3" style="width: 50%; text-align: left; font-weight: bold;">Outputs</td>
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

## Agitation Components

<table style="width: 30%;">
  <tr>
    <th style="font-size: 1.2em;">Agitator Motor</th>
    <th style="font-size: 1.2em;">Agitator VFD</th>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Agitator%20Motor.jpg?raw=true" alt="Agitator Motor" style="width: 100%;"/>
    </td>
    <td>
      <img src="https://github.com/PVA-Programming/Standards/blob/main/images/Diaphragm%20Pump%20Recirculation%20and%20Agitation/Agitator%20VFD.jpg?raw=true" alt="Agitator VFD" style="width: 100%;"/>
    </td>
  </tr>
    <td colspan="1" style="text-align: left; font-weight: bold;">Outputs</td>
    <td colspan="1" style="text-align: left; font-weight: bold;">Documentation</td>
  <tr>
    <td>
      <ul>
        <li><b><i>HIGH</i></b>: <code>AGITATE</code></li>
        <li><b><i>LOW</i></b>: <code>OFF</code></li>
      </ul>
    </td>
    <td>
      <a href="https://cdn.automationdirect.com/static/manuals/gs10m/gs10usermanual.html">DURAPulse GS10 Documentation
    </td>
  </tr>
</table>

---

### Recirc. and Agitation Operation

Running this operation switches off the SMEMA for the duration, toggles the outputs for the diaphragm pump and both ball valves (and agitator if enabled) to `HIGH`, and displays the countdown message: `Recirculating Material! Time Remaining: ##:## Press CONTINUE to Stop`

This operation blocks all other operations until it finishes or the operator cancels the operation. Clicking CONTINUE will stop the operation and display the warning message `WARNING: Operator denied timed recirculation. Timer has been reset.`

---

### Recirc. and Agitation Global Settings

- Material Agitator Controls
  - Toggle for 'Off' / 'On During Recirculation' modes

- Material Recirculation Controls
  - Toggle for 'Enable' / 'Disable' modes
  - Adjustable 'Recirculation Duration' field (0.1 min. to 300 min.) controls how long a [Recirc. and Agitation Operation](#recirc-and-agitation-operation) runs
  - Adjustable 'Recirculation Frequency' field (0.5 min. to 300 min.) controls the minimum amount of time that has to elapse between [Recirc. and Agitation Operations](#recirc-and-agitation-operation)
