# **<span class="underline">The Evohome Project</span>**

# Acknowledgements

This work builds upon the work by CrazyDiamond, Hydrogenetic and fullTalgoRythm. We're very grateful to them and the many other contributors.

# Disclaimer

This documentation has been developed by observing the messages sent
between the various Honeywell devices and is not supported or endorsed
in any way by Honeywell or Resideo. The use of this information to
control or monitor your home heating system is your own responsibility
although we not aware of any risk of damage to devices through the use
of these commands.

# Introduction

## Message Structure

The example messages are displayed using the following format:

***RQ --- *HGI* *CTL* --:------ 0002 001 00***

***RQ*** is an example of a message type and depending on the specific
message, this may be any of the following:  
***RQ =*** Request  
***RP =*** Response  
***I =*** Information  
***W =*** Write

The text ***"---"*** is a legacy message number field and this is not
usually used in messages between Evohome devices.  
  
***HGI*** and ***CTL*** are examples of labels used to represent
specific types of device IDs and ***"--:------"*** denotes a blank device
ID. All messages must contain 3 device IDs and at most, two of these may
be blank depending on the specific message. For your specific system
these labels must be replaced by actual device IDs.

List of the generic device labels used in the this document:

***CTL = 01:XXXXXX*** (Evohome controller)  
***UFH = 02:XXXXXX*** (Evohome underfloor heating temperature/actuator
e.g. HCE80)  
***TRV = 04:XXXXXX*** (Evohome radiator temperature/actuator TRV device
e.g. HR92)  
***DHW = 07:XXXXXX*** (Evohome domestic hot water temperature sensor)  
***OTB = 10:XXXXXX*** (Evohome Opentherm Bridge)  
***THM = 12:XXXXXX*** (Evohome Thermostat with setpoint schedule control
e.g. DTS92E)  
***BDR = 13:XXXXXX*** (Evohome BDR91 relay)  
***HGI = 18:XXXXXX*** (USB serial device e.g. HGI80)  
***GWY = 30:XXXXXX*** (Evohome RFG100 Gateway)  
***STA = 34:XXXXXX*** (Evohome Thermostat with or without setpoint
control e.g. T87RF)

The value ***"0002"*** is the command part of the message and the bulk of
the information presented in this guide covers the different commands
available. The value ***"001"*** indicates the length (in 16bit bytes) of
the final component of the message, its payload ***"00"*** in this
example. The payload contains various parameters related to the command
e.g. zone, temperature etc.

## Command Reference

[2.1 *Unknown*: 0x0001](#unknown-0x0001)

[2.2 External Sensor: 0x0002](#external-sensor-0x0002)

[2.3 Zone name: 0x0004](#zone-name-0x0004)

[2.4 System zone: 0x0005](#system-zone-0x0005)

[2.5 Schedule synchronisation: 0x0006](#schedule-synchronisation-0x0006)

[2.6 Relay heat demand: 0x0008](#relay-heat-demand-0x0008)

[2.7 Relay failsafe: 0x0009](#relay-failsafe-0x0009)

[2.8 Zone information: 0x000A](#zone-configuration-0x000a)

[2.9 Actuator device information: 0x000C](#actuator-device-information-0x000c)

[2.10 Signal test: 0x0016](#signal-test-0x0016)

[2.11 Localisation: 0x0100](#localisation-0x0100)

[2.12 Schedule: 0x0404](#zone-schedule-0x0404)

[2.13 Fault Log: 0x0418](#fault-log-0x0418)

[2.14 *Unknown*: 0x1030](#unknown-0x1030)

[2.15 Battery information: 0x1060](#battery-information-0x1060)

[2.16 Hot water setpoint: 0x10A0](#hot-water-setpoint-0x10a0)

[2.17 System information: 0x10E0](#system-information-0x10e0)

[2.18 Boiler/relay information: 0x1100](#boilerrelay-information-0x1100)

[2.19 Hot water temperature: 0x1260](#hot-water-temperature-0x1260)

[2.20 *Unknown*: 0x1290 8](#unknown-0x1290)

[2.21 Window sensor information: 0x12B0](#window-sensor-information-0x12b0)

[2.22 Device synchronisation: 0x1F09](#device-synchronisation-0x1f09)

[2.23 Hot water mode: 0x1F41](#hot-water-mode-0x1f41)

[2.24 Device binding: 0x1FC9](#device-binding-0x1fc9)

[2.25 *Unknown*: 0x1FD4](#unknown-0x1fd4)

[2.26 *Unknown*: 0x2249](#unknown-0x2249)

[2.27 *Underfloor heating setpoint*: 0x22C9](#underfloor-heating-setpoint-0x22c9)

[2.28 *Unknown*: 0x22D9](#opentherm-bridge-0x22d9)

[2.29 Setpoint information: 0x2309](#setpoint-information-0x2309)

[2.30 Setpoint override: 0x2349](#setpoint-override-0x2349)

[2.31 *Unknown*: 0x2389](#unknown-0x2389)

[2.32 Controller mode: 0x2E04](#controller-mode-0x2e04)

[2.33 Zone temperature: 0x30C9](#zone-temperature-0x30c9)

[2.34 *Unknown*: 0x3120](#unknown-0x3120)

[2.35 System date and time: 0x313F](#system-date-and-time-0x313f)

[2.36 Heat demand: 0x3150](#heat-demand-0x3150)

[2.37 Boiler control (opentherm bridge): 0x3220](#opentherm-information-0x3220)

[2.38 Actuator check: 0x3B00](#actuator-check-0x3b00)

[2.39 Actuator information: 0x3EF0](#actuator-information-0x3ef0)

[2.40 *Unknown*: 0x71AB](#unknown-0x71ab)

# Command reference

The payload decode information shown in this section uses the Python
slices syntax i.e. \[start:stop\] where the first nibble (4 bits) is
numbered 0.

## <span class="underline">2.1 *Unknown*: 0x0001</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Unknown.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>W --- <em>TRV</em> --:------ <em>CTL</em> 0001 005 0100000505</strong></p>
<p><strong>W --- <em>TRV</em> --:------ <em>STA</em> 0001 005 0200000505</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.2 External Sensor: 0x0002</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the temperature from an external sensor. This command appears to have other uses which are still to be fully documented.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0002 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0002 004 007FFF01</strong></p>
<p><strong>I --- <em>TRV</em> --:------ <em>TRV</em> 0002 004 007FFF01</strong></p>
<p><strong>I --- <em>HGI</em> --:------ <em>HGI</em> 0002 008 0000000202045601</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                     |
| ------------------- | -------- | ----------------------------------- |
| Unknown             | \[0:2\]  |                                     |
| Temperature         | \[2:6\]  | Value/256 = temperature (degrees C) |
| Unknown             | \[6:8\]  |                                     |
| Unknown             | \[8:12\] |                                     |

## <span class="underline">2.3 Zone name: 0x0004</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the zone name.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0004 002 0000</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0004 022 0000436C6F616B726F6F6D0000000000000000000000</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                 |
| ------------------- | -------- | ------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)              |
| Zone name           | \[2:44\] | Zone name (21 ASCII characters) |

## <span class="underline">2.4 System zone: 0x0005</span>

| **Description:** | Request to add or delete a zone.                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Examples:**    | **RQ --- *GWY GWY CTL* 0005 055 39FF37EF7FFF7FFF7FFF7FFF0002EF18FFFF000000EF7FFF7FFFDA051002260992061002260992071001F40DACA5650501000407187940** |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.5 Schedule synchronisation: 0x0006</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return information about the last exchange of schedule information between USB/RFG100 Gateway device and Controller.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><em><strong>RQ --- GWY CTL --:------ 0006 001 00</strong></em></p>
<p><em><strong>RP --- CTL GWY --:------ 0006 004</strong></em> <em><strong>00050000</strong></em></p>
<p><em><strong>RQ --- HGI CTL --:------ 0006 001 00</strong></em></p>
<p><em><strong>RP --- CTL HGI --:------ 0006 004 00050000</strong></em></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.6 Relay heat demand: 0x0008</span>

| **Description:** | Relay heat demand information.                |
| ---------------- | --------------------------------------------- |
| **Examples:**    | **I --- *CTL* --:------ *CTL* 0008 002 FC00** |

| **Payload decode:** |         |                                                           |
| ------------------- | ------- | --------------------------------------------------------- |
| Device              | \[0:2\] | Device number (0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Demand              | \[2:4\] | Heat demand (0-200)                                       |

## <span class="underline">2.7 Relay failsafe: 0x0009</span>

| **Description:** | Relay failsafe information.                           |
| ---------------- | ----------------------------------------------------- |
| **Examples:**    | **I --- *CTL* --:------ *CTL* 0009 006 FC00FFF900FF** |

| **Payload decode:** |         |                                                            |
| ------------------- | ------- | ---------------------------------------------------------- |
| Device              | \[0:2\] | Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| To do               |         |                                                            |

## <span class="underline">2.8 Zone configuration: 0x000A</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return zone configuration information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 000A 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000A 006 001001F40DAC</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                                         |
| ------------------- | -------- | ------------------------------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)                                      |
| Zone Flags          | \[2:4\]  | To do (add bit flag decode)                             |
| Min                 | \[4:8\]  | Minimum temperature (value/256 = temperature degrees C) |
| Max                 | \[8:12\] | Maximum temperature (value/256 = temperature degrees C) |

## <span class="underline">2.9 Actuator device information: 0x000C</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return actuator device(s) information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 000C 002 0300</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000C 006 000000139B34</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000C 012 03000011E3C5030000115B43</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                    |
| ------------------- | --------- | ------------------ |
| Zone                | \[0:2\]   | Zone number (0-11) |
| Device ID           | \[2:8\]   | Actuator device ID |
| Zone                | \[8:10\]  | Zone number (0-11) |
| Device ID           | \[10:16\] | Actuator device ID |

## <span class="underline">2.10 Signal test: 0x0016</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the signal strength between devices.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0016 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0016 002 0019</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 0016 002 0000</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 0016 002 0024</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                  |
| ------------------- | ------- | ---------------- |
| Unknown             | \[0:2\] | Fixed value 0x00 |
| Signal strength     | \[2:4\] |                  |

## <span class="underline">2.11 Localisation: 0x0100</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return localisation information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0100 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0100 005 00656EFFFF</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.12 Zone schedule: 0x0404</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the weekly zone setpoint schedule.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0404 007 007 00200008000100</strong></p>
<p><strong>RP --- <em>HGI CTL</em> --:------ 0404 048 0020000829010368816DCCC10D8030084051A0881DA8078F3D398303388B733A8A9A686CDACF8D1F7822FF1C2A5272C9</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                                                                           |
| ------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------- |
| Zone                | \[0:2\]   | Zone number (0-11)                                                                                                        |
| Message Number      | \[10:12\] | (1-n)                                                                                                                     |
| Message Total       | \[12:14\] | (0=first request, n=Total messages)                                                                                       |
| Schedule            | \[14:55\] | Zlib compressed weekly setpoints (variable package length, max = 41). To do (add info on uncompressed setpoint structure) |

## <span class="underline">2.13 Fault Log: 0x0418</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request and return fault log entries from the controller</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><strong>RQ --- <em>HGI CTL</em> --:------ 0418 003 000000<br />
RP --- <em>CTL HGI</em> --:------ 0418 022 000000B0040201000000C29393117FFFFF7000139B30</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                         |
| ------------------- | --------- | ----------------------- |
| Unknown             | \[0:2\]   | 00 Unknown              |
| Entry Type          | \[2:4\]   | (00=Fault,0x40=Restore) |
| Entry Number        | \[4:6\]   | Fault log entry number  |
| Todo                | \[6:10\]  |                         |
| Zone/Device         | \[10:12\] | (0-0xA, 0xFC etc)       |
| Device Type         | \[12:14\] | (1=Actuator,4=Sensor)   |
| Unknown             | \[14:18\] |                         |
| Date Time           | \[18:30\] |                         |
| Unknown             | \[30:38\] | fixed value 0xFFFF7000  |
| Device ID           | \[38:44\] |                         |

## <span class="underline">2.14 *Unknown*: 0x1030</span>

| **Description:** | Unknown (could this possibly be the failsafe values for BDR91?) |
| ---------------- | --------------------------------------------------------------- |
| **Examples:**    |                                                                 |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.15 Battery information: 0x1060</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the battery level information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><strong>I --- <em>TRV</em> --:------ <em>CTL</em> 1060 003 016401<br />
I --- <em>TRV</em> --:------ <em>CTL</em> 1060 003 00FF00</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                                                                           |
| ------------------- | ------- | ------------------------------------------------------------------------- |
| Zone/Device         | \[0:2\] | Zone (0-11) or Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Level               | \[2:4\] | Battery level                                                             |
| Unknown             | \[4:6\] | 0 or 1                                                                    |

## <span class="underline">2.16 Hot water setpoint: 0x10A0</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or set the hot water setpoint (differential read-only).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>GWY CTL</em> --:------ 10A0 001 00</strong></p>
<p><strong>RP --- <em>CTL GWY</em> --:------ 10A0 006 0016A80003E8</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 10A0 006 0016A80003E8</strong></p></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th><strong>Payload decode:</strong></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Unknown</td>
<td>[0:2]</td>
<td></td>
</tr>
<tr class="even">
<td>Setpoint</td>
<td>[2:6]</td>
<td>Setpoint temperature value/256 = temperature (degrees C)</td>
</tr>
<tr class="odd">
<td>Overrun</td>
<td>[6:8]</td>
<td>Unknown</td>
</tr>
<tr class="even">
<td>Differential</td>
<td>[8:12]</td>
<td>Differential temperature value/256 = temperature (degrees C)<br />
(read-only)</td>
</tr>
</tbody>
</table>

## <span class="underline">2.17 System information: 0x10E0</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return system information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><strong>RQ --- <em>HGI CTL</em> --:------ 10E0 001 00<br />
RP --- <em>CTL HGI</em> --:------ 10E0 038 000002FF0163FFFFFFFF000007D0010807DD45766F20436F6C6F720000000000000000000000</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.18 Boiler/relay information: 0x1100</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Boiler/relay control information (related to relay/boiler status)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>TRV</em> --:------ <em>TRV</em> 1100 008 00180400007FFF01</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 1100 008 FC180400007FFF01</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                      |
| ------------------- | --------- | ------------------------------------ |
| Device              | \[0:2\]   | 0x00 or 0xFC=Boiler                  |
| Cycle Rate          | \[2:4\]   | Cycles (/hour): value / 4            |
| Min                 | \[4:6\]   | Minimum on time (minutes): value / 4 |
| Unknown             | \[6:10\]  |                                      |
| Unknown             | \[10:16\] |                                      |

## <span class="underline">2.19 Hot water temperature: 0x1260</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the hot water temperature.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 1260 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 1260 003 00170E</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                                     |
| ------------------- | ------- | ----------------------------------- |
| Unknown             | \[0:2\] |                                     |
| Temperature         | \[2:6\] | Value/256 = temperature (degrees C) |

## <span class="underline">2.20 *Unknown*: 0x1290</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Unknown</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 1290 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 1290 003 003E22</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.21 Window sensor information: 0x12B0</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return window sensor information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 12B0 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 12B0 003 000000</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                    |
| ------------------- | ------- | ------------------ |
| Zone                | \[0:2\] | Zone number (0-11) |
| To do               |         |                    |

## <span class="underline">2.22 Device synchronisation: 0x1F09</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the device synchronisation time information which controls device sleep cycle.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 1F09 003 FF0843</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 1F09 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 1F09 003 000294</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

When a device hasn't heard from the controller for a while due to signal
problems it sends a regular 1F09 RQ to the controller every few minutes
and when the controller successfully receives one of these RQs it sends
an RP with a payload indicating how long until the next scheduled 1F09.
I interpret this as telling the device that it can go to sleep for this
period of time and then wake to receive the normal scheduled 1F09.  
***RQ --- *TRV CTL* --:------ 1F09 001 00***  
***RP --- *CTL TRV* --:------ 1F09 003 00045B***

## <span class="underline">2.23 Hot water mode: 0x1F41</span>

| **Description:** | Request or return the current hot water program mode. |
| ---------------- | ----------------------------------------------------- |
| **Examples:**    | To do                                                 |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.24 Device binding: 0x1FC9</span>

| **Description:** | Request or return device binding information. |
| ---------------- | --------------------------------------------- |
| **Examples:**    | To do                                         |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.25 *Unknown*: 0x1FD4</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Unknown (message sent by OT bridge and possibly Y87 thermostat control).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- --:------ --:------ <em>OTB</em> 1FD4 003 0053</strong></p>
<p>To do</p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.26 *Unknown*: 0x2249</span>

| **Description:** | Unknown, but related to now/next setpoint control. |
| ---------------- | -------------------------------------------------- |
| **Examples:**    | To do                                              |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.27 Underfloor heating setpoint: 0x22C9</span>

| **Description:** | Request or return the underfloor heating setpoint. |
| ---------------- | -------------------------------------------------- |
| **Examples:**    | To do                                              |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.28 Opentherm Bridge: 0x22D9</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return information from the OT bridge sent by controller every 5min. Payload of response seems to change frequently. Seems to be followed by the 0x3220 message exchange.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>CTL OTB</em> --:------ 22D9 001 00</strong></p>
<p><strong>RP --- <em>OTB CTL</em> --:------ 22D9 003 0013EC</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.29 Setpoint information: 0x2309</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the zone setpoint.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 2309 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 2309 003 000729</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 2309 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 2309 003 000729</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |      |                                                          |
| ------------------- | ---- | -------------------------------------------------------- |
| Zone                |[0:2] | Zone number(0-11)                                        |
| Setpoint            |[2:6] | Setpoint temperature value/256 = temperature (degrees C) |

## <span class="underline">2.30 Setpoint override: 0x2349</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Set a temporary, permanent or timed override of a zone's setpoint.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>W --- <em>GWY CTL</em> --:------ 2349 007 0001F400FFFFFF</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 2349 013 0001F400FFFFFF0064090607E0</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                             |
| ------------------- | --------- | --------------------------------------------------------------------------- |
| Zone                | \[0:2\]   | Zone number (0-11)                                                          |
| Setpoint            | \[2:6\]   | Setpoint temperature (0500-FFFF)                                            |
| Type                | \[6:8\]   | Override Type (0=None (follow schedule), 1=Temporary, 2=Permanent, 4=Timed) |
| Unknown             | \[8:14\]  | Unknown                                                                     |
| Time (minutes)      | \[14:16\] |                                                                             |
| Time (hours)        | \[16:18\] |                                                                             |
| Date (day)          | \[18:20\] |                                                                             |
| Date (month)        | \[20:22\] |                                                                             |
| Date (year)         | \[22:26\] |                                                                             |

## <span class="underline">2.31 *Unknown*: 0x2389</span>

| **Description:** | Unknown                                     |
| ---------------- | ------------------------------------------- |
| **Examples:**    | **I *TRV* --:------ *TRV* 2389 003 02FFFE** |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.32 Controller mode: 0x2E04</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the controller mode.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 2E04 001 FF</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 2E04 008 01FFFFFFFFFFFF00</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 2E04 008 01FFFFFFFFFFFF00</strong></p>
<p><strong>W --- <em>GWY</em> --:------ <em>CTL</em> 2E04 008 01FFFFFFFFFFFF00</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                          |
| ------------------- | --------- | ------------------------------------------------------------------------ |
| Mode                | \[0:2\]   | Program mode (0=Auto, 1=Heating Off, 2=Eco, 3=Away, 4=Day off, 7=Custom) |
| Time (minutes)      | \[2:4\]   |                                                                          |
| Time (hours)        | \[4:6\]   |                                                                          |
| Date (day)          | \[6:8\]   |                                                                          |
| Date (month)        | \[8:10\]  |                                                                          |
| Date (year)         | \[10:12\] |                                                                          |
| Type                | \[12:14\] | Program type (0=Permanent, 1=Timed)                                      |

## <span class="underline">2.33 Zone temperature: 0x30C9</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the zone temperature or a list of zone temperatures.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>TRV</em> --:------ <em>TRV</em> 30C9 003 000729</strong></p>
<p><strong>RQ --- <em>GWY CTL</em> --:------ 30C9 001 00</strong></p>
<p><strong>RP --- <em>CTL GWY</em> --:------ 30C9 003 000729<br />
I --- <em>CTL</em> --:------ <em>CTL</em> 30C9 030 0007D00107E00207C70407E90507930607810707A80807D90907300B0864</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                     |
| ------------------- | -------- | ----------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)                  |
| Temperature         | \[2:6\]  | Value/256 = temperature (degrees C) |
| Zone                | \[6:8\]  | Zone number (0-11)                  |
| Temperature         | \[8:12\] | Value/256 = temperature (degrees C) |

The payload of this message contains the current temperature of a
zone/all zones, *or* the current temperature as measured by a device
which is/could be in a zone (e.g. a HR92, or a T87RF, but not a CS92).

**Message/Command types:**

***I***: the controller sends out the temperature of all zones every
***Sync Interval***. The payload length is a multiple of 3 (note a payload
length of 24, below â€“ the payload is truncated here for convenience).

***I --- *CTL* --:------ *CTL* 30C9 024 00085801081002...***

The controller's payload is an array. See an example (non-truncated) for
zones 0-7, below (note the first two bytes of each block, below):

000858 010810 020789 030792 047FFF 050770 0607B6 070829

***RQ/RP:*** the controller will respond to an RQ with the current
temperature of a <span class="underline">zone</span>.

***RQ --- *HGI CTL* --:------ 30C9 001 06***

***RP --- *CTL HGI* --:------ 30C9 003 0607B6***

***I:*** a <span class="underline">device</span> will report its current
temperature every sync interval (?), and when a significant change
occurs(?).

***I --- *STA* --:------ *STA* 30C9 003 030852***

***I --- *TRV* --:------ *TRV* 30C9 003 0307FB***

Note that in this case (from a device, not from a controller), the
***zone\_idx*** (***03*** in ***03085*2**) is the ***parent\_zone*** of the
device, and the temperature is of the device, not the zone's
temperature.

It is unlikely that a device (especially battery-powered devices) will
respond to a ***RQ***.

**Payload decode:**

Temperatures are sent as hexadecimal values that appear to be signed
(twos-complement). Thus, the maximum positive value is 0x7FFF, but this
appears to be used to represent an invalid temperature.

For a message broadcast from a device (won't work for negative values):

{

  "parent\_zone": payload\[:2\],

  "temperature": int(payload\[2:6\], 16) / 100 if payload\[2:6\] \!= "7FFF" else None

}

For a payload of "0607B6", this will give:

{
  "parent\_zone": "06",
  "temperature": 19.74
}

For a payload of ***"04FEA2"***, the temperature should be ***-3.50***.
(using two's complement).

**Limitations:**

The confidence in this data is high, but negative temperature still need
to be checked. Also, what happens to a zone's temperature when a device
stops reporting its temperature?

## <span class="underline">2.34 *Unknown*: 0x3120</span>

| **Description:** | Unknown (message possibly sent by offset thermostat control). |
| ---------------- | ------------------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3120 007 0070B0000000FF***     |

| **Payload decode:** | To do |
| ------------------- | ----- |

## <span class="underline">2.35 System date and time: 0x313F</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the system date and time.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>TRV CTL</em> --:------ 313F 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 313F 009 00FC820064090607E0</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 313F 009 00600037120D0407E1</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                  |
| ------------------- | --------- | ------------------------------------------------ |
| Value               | \[2:4\]   | FC (write to device) or 60 (write to controller) |
| Time (seconds)      | \[4:6\]   |                                                  |
| Time (minutes)      | \[6:8\]   |                                                  |
| Time (hours)        | \[8:10\]  |                                                  |
| Date (day)          | \[10:12\] |                                                  |
| Date (month)        | \[12:14\] |                                                  |
| Date (year)         | \[14:18\] |                                                  |

## <span class="underline">2.36 Heat demand: 0x3150</span>

| **Description:** | Heat demand information from zone or device.    |
| ---------------- | ----------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *CTL* 3150 002 0A00*** |

| **Payload decode:** |         |                                                                           |
| ------------------- | ------- | ------------------------------------------------------------------------- |
| Zone/Device         | \[0:2\] | Zone (0-11) or Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Demand              | \[2:4\] | Heat demand (0-200)                                                       |

## <span class="underline">2.37 Opentherm information: 0x3220</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return opentherm values from the boiler via an opentherm bridge.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000050000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C00500FF</strong></p>
<p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000110000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C0110000</strong></p>
<p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000120000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0040120100<br />
RQ --- <em>CTL OFG</em> --:------ 3220 005 0080130000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0070130000<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 0080190000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C0194280<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 00801A0000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00701A0000<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 00801C0000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C01C3C80<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 0080730000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0070730000</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Flag                | \[2:4\]  | Unknown)                              |
| Parameter           | \[4:6\]  | Opentherm parameter                   |
| Value               | \[6:10\] | Value (for temperature divide by 256) |

## <span class="underline">2.38 Actuator check: 0x3B00</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Actuator check message.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>BDR</em> --:------ <em>BDR</em> 3B00 002 00C8</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 3B00 002 FCC8</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| Device              | \[0:2\] | 0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler |
| Status              | \[2:4\] | Device Status (0-200)                     |

## <span class="underline">2.39 Actuator information: 0x3EF0</span>

| **Description:** | Actuator information.                             |
| ---------------- | ------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3EF0 003 00C8FF*** |

| **Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Status              | \[2:4\] | Device status (0-200) |
| Unknown             | \[4:6\] | Fixed value 0xFF      |

## <span class="underline">2.40 Actuator state: 0x3EF1</span>

| **Description:** | Actuator status information. |
| ---------------- | ---------------------------- |
| **Examples:**    | To do                        |

| **Payload decode:** |         |  |
| ------------------- | ------- |  |
| Unknown             | \[0:2\] |  |
|                     |         |  |
|                     |         |  |
|                     |         |  |

## <span class="underline">2.41 *Unknown*: 0x71AB</span>

| **Description:** | Unknown and not frequently observed. May simply be a corrupted message. |
| ---------------- | ----------------------------------------------------------------------- |
| **Examples:**    | ***RQ --- *HGI CTL* --:------ 71AB 001 00***                            |

# Device communication details

This section is intended to describe the messages sent or received by
specific types of device.

# Serial Devices 

There are several 868Mhz USB devices which may be used to interface with
an Evohome system:

  - Honeywell HGI80 (Note: in order to send messages using this device
    the specific device ID **18:000730** must be used and hence it is
    unable to emulate messages from other devices)

  - NanoCUL (add list of firmware links)

  - In-circuit Signalduino (modified firmware to be published)

  - Others?
