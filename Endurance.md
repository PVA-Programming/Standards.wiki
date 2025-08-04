# Endurance Hardware Configuration and OEM Setup Guide


![Picture1](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture1.png?raw=true)

![Picture2](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture2.png?raw=true)

![Picture3](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture3.png?raw=true)

![Picture4](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture4.png?raw=true)

![Picture5](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture5.png?raw=true)

![Picture6](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture6.png?raw=true)

![Picture7](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture7.png?raw=true)

![Picture8](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture8.png?raw=true)

![Picture9](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture9.png?raw=true)

![Picture10](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture10.png?raw=true)

![Picture11](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture11.png?raw=true)

PVA Tech Note

![Picture12](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture12.png?raw=true)

![Picture13](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture13.png?raw=true)

Endurance Hardware Configuration and OEM Settings

![Picture14](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture14.png?raw=true)

![Picture15](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture15.png?raw=true)

![Picture16](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture16.png?raw=true)

Index Links

![Picture17](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture17.png?raw=true)

Hardware Configuration

![Picture18](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture18.png?raw=true)

Download PLC Project

![Picture19](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture19.png?raw=true)

Download Technosoft Drive Program

![Picture20](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture20.png?raw=true)

User Login and Entering OEM Setup

![Picture21](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture21.png?raw=true)

Accessing UniApps Menu

![Picture22](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture22.png?raw=true)

Exiting UniApps Menu

![Picture23](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture23.png?raw=true)

OEM Settings

![Picture24](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture24.png?raw=true)

Dispense Pump Selection

![Picture25](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture25.png?raw=true)

Material Supply Type

![Picture26](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture26.png?raw=true)

Material Dispense Settings

![Picture27](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture27.png?raw=true)

System IO

![Picture28](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture28.png?raw=true)

![Picture29](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture29.png?raw=true)

![Picture30](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture30.png?raw=true)

![Picture31](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture31.png?raw=true)

![Picture32](https://github.com/Rwinne/Standards/blob/main/images/Endurance/Picture32.png?raw=true)

Hardware Configuration

Download PLC Project

Connect to PLC – USB Cable

Attach USB cable from PC to PLC.

Once plugged in, click ‘PC - PLC Communication’ on the ‘PLC’ menu to verify communication to the PLC.

The PLC will show up as such.

UniLogic Software Download

Once connected, start the project download by selecting…

-> ‘PLC’ menu

-> Clicking ‘Download’ dropdown list arrow

-> ‘Full Download with Upload’

This will download the project, an uploadable copy of the project, and all media and user manual files to the PLC.

DataTable Downloads

After downloading the main program above, the DataTables will need to be written to.

Scroll to the bottom of the ‘Solution Explorer’ window and select the ‘Recipe Table’.

Then select the ‘Data Tables’ from the menu and click ‘Write All DT values to PLC’. This will copy default values into each of the Dispense recipes.

Select the ‘Workbench Table’ item in the ‘Solution Explorer’ window and do the same for it.

Note: This step is only required if the system is Standalone and has an attached Workbench Table option.

Download Technosoft Drive Program(s)

Verify Hardware ID switches are set correctly

Dipswitch 1-8 positioning are back of drive to front of drive, or inside of cabinet towards outside of cabinet.

1 = ON (Dipswitch pushed left)

0 = OFF (Dipswitch pushed right)

Example: Dipswitches 12345678 -> 10000011 -> Hardware ID: 3, CAN Enabled

Dipswitch 2 thru 8: Hardware ID

Note: Bits are binary and reversed from dipswitch direction.

Dipswitch 8 is ID-Bit0, dipswitch 7 is ID-Bit1, etc

Verify CAN/TML switch set correctly

Dipswitch 1: CANopen Enable

Setting: ON for all drives

Final Switch Setup

Amp 1 Setting: 10000011 -> Hardware ID 3

Amp 2 Setting: 10000100 -> Hardware ID 4

Amp 3 Setting: 10000101 -> Hardware ID 5

Note: These switches need to be set before powering on. Also, any change after power up requires cycling power to machine.

Connect to 1st drive via serial cable to PC

Copy and Download Drive Files

Note: Current firmware version is Rev I.

Location:  (or latest version)

Endurance_Technosoft_Amp1_Config_Ver_1.1

Controls pump on right side, while facing HMI.

Endurance_Technosoft_Amp2_Config_Ver_1.1

Controls pump on left side, while facing HMI.

Endurance_Technosoft_Amp3_Config_Ver_1.0

Controls Dynamic Mixer motor.

Copy folders to local computer:

Open EasyMotion Studio

Select “Communication -> Setup” from the top file menu.

Channel Type: RS232

CAN Protocol: CANOpen

Port: COM# (Use windows assigned COM port serial cable is connected to -> Check “Device Manager” if unknown)

Baud Rate: 115200

**Axis ID of drive/motor: Set to the Amp # serial cable is connected to

Click OK

If successful, bottom status bar should now read “Online” and Axis ID should be set to the previously selected drive #.

Open respective program based on previously selected Axis ID

Select “Application -> Setup -> Download to Drive/Motor” to download program to drive

Check bottom status bar for status. When complete, click “Red X” in top toolbar to reset drive.

Close program and connect to other drive and repeat steps A-H for other drive Axis ID, if present.

User Login and Entering OEM Setup

Logging in as OEM user

OEM access is protected by a username and password login.

Press the Login button on the Home screen.

On the popup dropdown list, press the blank field at the top. This username must be typed manually into the login field.

OEM User

PVA

Password: 4544

Note: Username is all capital letters.

Other Users

Operator

Password: 1111

Technician

Password: 2222

Manager

Password: 3333

Customer

Password: Temporary Password Only

Entering OEM Setup

Once logged in, the ‘OEM’ access button will show up on the bottom left corner of the Home screen.

Accessing UniApps Menu

If the program is already downloaded into the UniStream, first log in as an OEM user to gain access to UniApps.

Press and Hold the top right corner of the HMI screen, as highlighted below.

Until a drop-down list is shown.

Press ‘UniApps’ to access the menu.

Exiting UniApps Menu

When in the UnitApps screens, Press and Hold the top right corner of the HMI screen, as highlighted below.

Until a drop-down list is shown.

Press ‘UserApp’ to return to the main program screen.

OEM Settings

Dispense Pump Selection

Each material delivery side can be configured independently of the other.

Press the white pump name box to choose the pump type from a dropdown list.

Pump type can also be left as ‘None’.

As each type is chosen, the available configuration options below will change and are automatically populated with default values.

Note: As noted on screen, with any Material Delivery Pump or Dispense Standalone/Integrated changes, the system should have power reset to correctly initialize the Technosoft drives and remote Modbus connection. This can be done after setting up all of the OEM settings.

Servo Gear Pump (SGP)

Gearbox Ratio

Default: 20.0:1

Motor Encoder (cnts/rev)

Default: 8000

Gearpump (ml/rev)

Default: 6.000

Max Speed (cnts/sec)

Default: 213400

Note: For Zenith pumps change to 550000

Acceleration (cnts/sec2)

Default: 500000

Max PSI (psi)

Pressure transducer max range.

Default: 3000

Over Pressure PSI (psi)

Max allowable material process pressure before triggering a fault.

Default: 2000

Actual Max Flow Rate (ml/min)

Shows the resultant max flow rate based on this pumps OEM settings

Note: Read only at this time.

Preload Timeout (sec)

Time to allow servo pumps to run and pressurize material process pressure, before triggering a fault.

Default: 15

Preload Rate (ml/min)

Default: 50.00

Servo Piston Pump (SPP)

Gearbox Ratio

Default: 20.0:1

Motor Encoder (cnts/rev)

Default: 8000

Ballscrew (ml/rev)

Default: 3.879

Piston Capacity (ml)

Displaced material from full piston stroke.

Default: 85.00

Piston Refill Max (ml)

Max refill target.

Default: 80.00

Max Speed (cnts/sec)

Default: 412476

Acceleration (cnts/sec2)

Default: 500000

Piston Refill Rate (cnts/sec)

Default: 412476

Max PSI (psi)

Pressure transducer max range.

Default: 3000

Over Pressure PSI (psi)

Max allowable material process pressure before triggering a fault.

Default: 2000

Refill Timeout (sec)

Time to wait for piston rod to seat on sensor, after moving to refill position. Indicates low material supply pressure if this fault triggers.

Default: 40

Actual Max Flow Rate (ml/min)

Shows the resultant max flow rate based on this pumps OEM settings

Note: Read only

Preload Timeout (sec)

Time to allow servo pumps to run and pressurize material process pressure, before triggering a fault.

Default: 15

Preload Rate (ml/min)

Default: 50.00

Max Over Preload (%)

Percentage of current Preload Setpoint.

Ie: 10% with a preload setpoint of 150psi would give a preload pass window of 150-165psi.

It’s the amount of allowable pressure over the preload setpoint that process pressure can be at before the relieve pressure routine is triggered at the beginning of a dispense.

Servo Cartridge Pump (SCTP)

Gearbox Ratio

Default: 45.0:1

Motor Encoder (cnts/rev)

Default: 8000

Ballscrew (ml/rev)

Default: 33.208

Cartridge Capacity (ml)

Default: 591.47

Max Speed (cnts/sec)

Default: 357745

Acceleration (cnts/sec2)

Default: 500000

Load/Unload Rate (cnts/sec)

Default: 350000

Bleed Rate (cnts/sec)

Default: 112500

Empty Level (counts)

Cartridge empty level position.

Default: 10237500

Load Position (counts)

Position rams will move to during the Load Cartridge routine.

Default: 4860000

Max PSI (psi)

Pressure transducer max range.

Default: 500

Over Pressure PSI (psi)

Max allowable material process pressure before triggering a fault.

Default: 475

Depressurize Target (psi)

Default: 25

Color Sensor

Check to enable material cartridge color sensor

Default: Disabled

Actual Max Flow Rate (ml/min)

Shows the resultant max flow rate based on this pumps OEM settings

Note: Read only

Preload Timeout (sec)

Time to allow servo pumps to run and pressurize material process pressure, before triggering a fault.

Default: 15

Preload Rate (ml/min)

Default: 112.50

Pneumatic Cartridge Pump (SCTP)

Cartridge Capacity (ml)

Default: 591.46

Max PSI (psi)

Default: 500

Over Pressure PSI (psi)

Default: 400

Color Sensor

Check to enable material cartridge color sensor

Default: Disabled

PSI Feedback

Check to enable material process pressure transducer

Default: Disabled

PSI Setpoint

Check to enable usage of E-P Regulator to control material process pressure / cartridge pressure

Default: Disabled

Material Supply Type

Each pumps material supply can also be configured independently of the other.

Press the white pump name box to choose the material supply type from a dropdown list.

Note: Only applies to Gearpump and Piston Pump types. Pneumatic and Servo Cartridge drives won’t have any material supply options.

Tank Supply

PSI Feedback

Check to enable material tank pressure feedback

Default: Disabled

PSI Setpoint

Check to enable usage of E-P Regulator to control material supply pressure

Default: Disabled

Max PSI (psi)

Max material pressure setpoint

Default: 145

Agitator

Check to enable the in-tank agitator

Default: Disabled

Vacuum Pump

Check to enable the vacuum pump and material tank degas routines

Default: Disabled

Material Level Type

Low Level Sensor / Tank Float

Digital input for low level status

Low Level Scale (Master)

Serial interface with GSE scale indicator for use with a material weight scale

Receives broadcast material weight from scales in kg/lb units

Allows this system to control and transmit weight unit swap between kg/lb

Use Master if only a single Endurance system is present OR if Tx lines are wired in from scales and another Endurance system is present and set the second system as Slave

Low Level Scale (Slave)

Serial interface with GSE scale indicator for use with a material weight scale

Receives broadcast material weight from scales in kg/lb units

Receives and sets system weight scale units to kg/lb value received from scales

Must have another Endurance connected to scales and set as Master to function correctly

Slave system does not have Tx lines wired in from scales

Max Material Weight (lbs)

Used for material weight scale gauge on HMI

Default: 100

Vent Time (sec)

Time to allow tank material pressure to vent before starting vacuum degas routine

Default: 30

Cartridge Supply

PSI Feedback

Check to enable material tank pressure feedback

Default: Disabled

PSI Setpoint

Check to enable usage of E-P Regulator to control material supply pressure

Default: Disabled

Max PSI (psi)

Max material pressure setpoint

Default: 70

Color Sensor

Check to enable material cartridge color sensor

Default: Disabled

Pail Pump Supply

PSI Feedback

Check to enable material tank pressure feedback

Default: Disabled

PSI Setpoint

Check to enable usage of E-P Regulator to control material supply pressure

Default: Disabled

Max PSI (psi)

Max material pressure setpoint

Default: 70

Material Level Type

Low Level Sensor / Tank Float

Digital input for low level status

Low Level Scale (Master)

Serial interface with GSE scale indicator for use with a material weight scale

Receives broadcast material weight from scales in kg/lb units

Allows this system to control and transmit weight unit swap between kg/lb

Use Master if only a single Endurance system is present OR if Tx lines are wired in from scales and another Endurance system is present and set the second system as Slave

Low Level Scale (Slave)

Serial interface with GSE scale indicator for use with a material weight scale

Receives broadcast material weight from scales in kg/lb units

Receives and sets system weight scale units to kg/lb value received from scales

Must have another Endurance connected to scales and set as Master to function correctly

Slave system does not have Tx lines wired in from scales

Max Material Weight (lbs)

Used for material weight scale gauge on HMI

Default: 100

Material Dispense Settings

Standalone System

Atom Air

Check to enable atom air function on the dispense valve

Default: Disabled

Hand Trigger

Check to enable a hand trigger button to start the dispense

Default: Disabled

Foot Pedal

Check to enable a foot pedal option to start the dispense

Default: 70

Pressure Feedback

Check to enable pressure feedback at the dispense point / valve

Default: Disabled

Max Pressure (psi)

Default: 3000

Over Pressure PSI (psi)

Default: 2000

Dynamic Mixer

Check to enable the dynamic mixer option for the dispense valve

Default: Disabled

Max Speed (cnts/sec)

Default: 250000

Acceleration (cnts/sec2)

Default: 150000

Autopurge

Check to enable autopurge functionality

Default: Disabled

Autopurge Position Check

None

No sensor / home position for valve

Sensor

Check to enable sensor / home position for valve to be in during autopurge

Fault

Check to enable fault if autopurge is required and valve is not at home position for purge to run

Time to Fault (sec)

Default: 10

Workbench

Check to enable remote workbench table option

Default: Disabled

Encoder Axis

Check to enable each axis of motion tracked on the workbench arm

Default: Disabled

Max Positions

Max number of workbench positions in a recipe

Default: 100

Integrated System

Local Valve

Check if endurance has valve control (the valve is on an output on endurance I/O and shows up on endurance schematics)

Atom Air

Check to enable atom air function on the dispense valve

Requires local valve to be checked first

Default: Disabled

Dynamic Mixer

Check to enable the dynamic mixer option for the dispense valve

Default: Disabled

Max Speed (cnts/sec)

Default: 250000

Acceleration (cnts/sec2)

Default: 150000

System IO

Note: Some IO that shows up on Inputs / Outputs page will show up on Workbench page as well. Inputs / Outputs page refers to main Endurance cabinet, and Workbench page refers to Workbench cabinet.

Inputs

Note: Some inputs overlap and have multiple uses. Ie: Pneumatic Cartridge Full and Servo Cartridge Low. This is ok as they are separate options and not used concurrently.

Outputs

Analog

Raw fields show the current voltage reading for each analog.

Inputs showing max value, 32767, typically means nothing is connected and the value is floating.

0 – 32767 = 0 – 10 volts

Outputs show the value currently being sent.

0 – 32767 = 0 – 10 volts

Analog Calibration

Select Analog

Press the arrows to scroll through available analogs or press the analog name in the white box to show a scrollable list.

Exit

Press to close calibration window.

Range Zero - Raw

Raw value at zero psi

Range Max - Raw

Raw value at max psi

Current Raw

Current analog raw value

Range Zero - Units

Units (PSI) value at zero raw value

Range Max – Units

Units (PSI) value at max raw value

Current Units

Current calculated units value

Calibrate - Voltage Range

Enter voltage range of sensor

Press Calibrate to convert and store voltage range to raw range

Min/Max voltage: 0 – 10v converts to raw range of 0 – 32767

Calibrate - Zero

Enter Raw zero value

Or press and hold Set button to take current raw values’ average and store in Raw field

Enter Units zero value

Press Calibrate to store zero offset

Calibrate – High (Not used)

Enter high value for Raw or press and hold Set button to take current raw values’ average and store in Raw field

Enter high value for Units

Press Calibrate to store high range setpoints

Workbench

OEM Settings / Troubleshooting

Fluid Delivery Names

Each material side can be renamed as needed.

Changing this string will change the onscreen string throughout the Endurance HMI.

8 character maximum.

Default: “Pump”

Note: These should always be renamed from default before shipment.

Modbus Communication

B&R: Pass

When connected, this should be continually counting up for each comm cycle between the PLC and B&R.

B&R: Fail

Value higher than zero indicates dropped/missing responses from B&R.

Status

Connected with no errors

Not connected

Connected, but error in Modbus commands

B&R: Analog/Digital IO Tests

At the very least, working comms should be seen by pressing and releasing the EStop button.

PLC Slave: Pass

When connected to a remote system, this should be continually counting up for each comm cycle between the PLC and remote PC.

PLC Slave: Fail

Value higher than zero indicates dropped/missing responses from remote PC.

Clients

This should be 1 when successfully connected to Portal.

PLC Salve: Index’s

Shows Modbus values being received from remote system (Recipe).

Shows Modbus values available to be read by remote system (Error/State).

Weight Scales Communication

GSE Scale Indicators are setup the same as on Portal machines.

They should be broadcasting a string to the PLC, formatted like the one seen at the bottom of the HMI.

Rx Length

Length of received string. Should always be 17 characters.

Weight Value

Converted numeric value of Weight String.

Weight String

Parsed 7-character weight value from received string.

Units String

3-character units field, led by a space.

Represents current unit selection.

Raw String

Unparsed string last received from scales. Length should be RX Length from above.

Weight Units

Tap ‘kg’ or ‘lb’ radio buttons to select units.

Sends a simulated keypress command to the Scale Indicators to change units.

Weight should convert and be seen on both the Scale Indicator and HMI.

Slave System

Function disabled if Slave System.

Updated automatically based on received weight string units.

CANopen Network Communication

SDO Test Messages

Can be used to send any correctly formatted SDO message to one of the Technosoft drives. This data is found in the Technosoft_CANopen_Manual.pdf.

Value (INT)/(UINT) fields

Some SDO messages specifically require UINT (or INT) value. Use the radio button to select the type of value needed and input the numeric.

Function Enable

Check to enable the manual Send function.

This enable is reset on startup, so no rogue values are ever sent during normal operation.

Send

Pressing the send button will break the latch and send a message, using the current values entered on the screen.

Message is only sent once.

CAN Sniffer

Pressing the gray Rx/Tx Enabled/Disabled box to choose the current logging mode.

Tx/Rx Enabled

Logs all CANopen messages on the network.

Rx Enabled

Logs only messages received FROM the Technosoft drives.

Tx Enabled

Logs only messages sent TO the Technosoft drives from the PLC.

Disabled

No message logging.

Note: When finished troubleshooting, set CAN Sniffer Mode to Disabled.

Fault Bypass

Used to disable all fault logic in the system.

Note: For troubleshooting ONLY.

Note: Automatically disabled on power cycle.

Notice

This document, including the information contained herein, is the property of Precision Valve & Automation, Inc. and is considered confidential and proprietary information.  It is delivered on the express condition that it not be used, disclosed, or reproduced in whole or in part, for any reason without prior written consent of Precision Valve & Automation, Inc.