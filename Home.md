#**Ghettostation** 
Simple Antenna tracker

## Protocols:<br>
Mavlink (Ardupilot / Autoquad/ PixHawk/ ...)<br>
UAVTalk (OpenPilot / Taulabs)<br>
MSP (Multiwii)<br>
LTM (Internal Ghettostation light protocol)<br>
NMEA (NMEA GPS ASCII)<br>
UBLOX (UBLOX GPS binary)<br>
SPort (SmartPort Frsky telemetry)<br>

## BOM (Bill of Materials)
* 1x Arduino Mega 2560 (https://es.banggood.com/Geekcreit-MEGA-2560-R3-ATmega2560-MEGA2560-Development-Board-With-USB-Cable-For-Arduino-p-73020.html)
* 1x LCD2004 20x4 (https://es.banggood.com/5V-2004-20X4-204-2004A-LCD-Display-Module-Blue-Screen-For-Arduino-p-915064.html)
* 1x I2C interface for LCD pcf8574 (https://es.banggood.com/PCF8574-LCD1602-Adapter-I2CIICTWI-Serial-Interface-Module-Board-LCD-Converter-For-Arduino-p-1056942.html)
* 1x Stepdown adjustable power module (https://es.banggood.com/LM2596-DC-DC-Verstellbar-Step-Down-Schaltregler-Power-Supply-Module-p-88252.html)
* 1x (or 2x for Frsky R9M mod)  Bluetooth module (https://es.banggood.com/HC-05-Wireless-Bluetooth-Serial-Transceiver-Module-Slave-And-Master-p-908621.html) 
* 3x https://www.banggood.com/10pcs-Momentary-Button-Switches-ONOFF-Push-Button-Mini-Switches-250V-0_5A-p-1046059.html
* 2x MG995 Servo (https://www.banggood.com/MG995-High-Torgue-Mental-Gear-Analog-Servo-p-73885.html)
* 1x XT60 male (https://www.banggood.com/2Pcs-XT60-500V-30A-Male-Female-Bullet-Connectors-Plug-Sockets-p-1257166.html)
* 3x RCA connector (https://www.banggood.com/4PCS-RCA-Terminals-Audio-Chassis-Panel-Mount-Socket-Connector-p-1069393.html)
* 1x 100ohm resistor
* 1x 5V Buzzer

## 3D printed case
Download: https://www.thingiverse.com/thing:3676797
![](https://github.com/demianbadin/Ghettostation/blob/master/New_case_3D.jpg?raw=true)

Assemble instructions for the tower: https://github.com/demianbadin/Ghettostation/raw/master/Docs/ATrack-05-01-01__Assembly_Procedure_Notes_.pdf

## Wiring
![](https://github.com/demianbadin/Ghettostation/blob/master/Mega2560-Schematic.png?raw=true)

## Configuration
1. Get Arduino IDE (http://arduino.cc/en/Main/Software#toc2) 
2. Clone Ghetto repo to your PC (https://github.com/demianbadin/Ghettostation/archive/master.zip)
3. Optional: Edit Config.h according to your needs
Read all the comments, to understand what those settings are for.
4. Compile & upload to your board

### First Startup

Ghettostation load at startup the latest settings profile loaded.
For the first power-up it will start with first profile with default values. 
Go in the **"Config"** menu, and set your servos endpoints & angle settings.
When configured it will save them in the actual loaded profile.

You have 4 different settings profiles you can use.
Change profile from the **"Switch Settings"**. Then configure the other profile according to your needs to.

**Navigate through LCD menu:**
To navigate on the menu use the left/right keys to get up/down or change values, and enter to validate. 
Going back is done by pressing Enter more than a second.

### Menu Settings
* SERVOS -> PAN/TILT 
 * MINPWM:   pwm value for max PAN counter clockwise rotation or min TILT position.
 * MAXPWM:   pwm value for max PAN clockwise rotation or max TILT position.
 * MINANGLE: PAN angle counter clockwise from neutral or min TILT angle relative to horizon gave by MINPWM value. (always positive for PAN, can be negative for TILT if your antenna can point to the ground)
 * MAXANGLE: PAN angle clockwise from neutral or max TILT angle gave by MAXPWM value. (always positive)
 * TEST:     Test servo configuration. 
* TELEMETRY:
 * PROTOCOL Select telemetry protocol here
 * BAUDRATE:  Select telemetry baudrate here.
* OTHER:
 * OSD: enable/disable OSD display
 * BEARING METHOD: select required bearing reference method
 * BATTERY ALERT: set voltage divider ratio for groundstation low voltage alarm
* SWITCH SETTINGS: Change setting profile ( from 1 to 4 ) 