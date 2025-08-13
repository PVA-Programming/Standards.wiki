# Diaphragm Pump Recirculation and Agitation
**Document Revision: A**
## Revision History

| REV LEVEL | REV DESCRIPTION                                             | DATE        | INITIALS |
|-----------|-------------------------------------------------------------|-------------|----------|
| -         | TRANSPOSED FROM CODE MODULE FROM LIGH7444 A1752             | N/A         | N/A      |
| A         | OVERHAUL OF CODE MODULE AND DOCUMENTATION                   | 8/11/2025   | JBS      |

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

### Recirc. and Agitation Settings

- Material Agitator Controls
  - Toggle for 'Off' / 'On During Recirculation' modes

- Material Recirculation Controls
  - Toggle for 'Enable' / 'Disable' modes
  - Adjustable 'Recirculation Duration' field (0.1 min. to 300 min.) controls how long a [Recirc. and Agitation Operation](#recirc-and-agitation-operation) runs
  - Adjustable 'Recirculation Frequency' field (0.5 min. to 300 min.) controls how the minimum amount of time that has to elapse between [Recirc. and Agitation Operations](#recirc-and-agitation-operation)

---

### Recirc. and Agitation Operation

Running a recirc. and agitation operation turns off the SMEMA for the duration, toggles the outputs for the diaphragm pump and both ball valves to `HIGH`, and displays the countdown message: `Recirculating Material! Time Remaining: ##:## Press CONTINUE to Stop`

This operation blocks all other operations until it finishes or the operator cancels the operation. Clicking CONTINUE will stop the operation and display the warning message `WARNING: Operator denied timed recirculation. Timer has been reset.`

---

## Programming Notes

### Manual Mode

Standalone controls for 'Recirc. and Agitation':
- Single-press button to begin a [recirc. and agitation operation](#recirc-and-agitation-operation)
  - Displays message `Enable recirculation in Setup to manually recirculate.` if disabled in Setup
  - Runs timed recirculation (and agitation if enabled)
- Adjustable duration field (0.1 min. - 300 min.) for running timed recirc.
- Toggle button for enabling/disabling the agitator
- Single-press 'Apply to Auto' button that applies duration and agitator settings to Auto Mode
  - Displays message `Recirculation Duration Saved to Setup Tree!` when clicked

### Auto and Cycle-Stop Modes

Leaving the equipment idle in these modes results in a [recirc. and agitation operation](#recirc-and-agitation-operation) dependent on [settings](#recirc-and-agitation-settings).

### Detailed information is available on the [Programming Standards Wiki](https://github.com/PVA-Programming/Standards/wiki/Diaphragm-Pump-Recirc.-and-Agitation)