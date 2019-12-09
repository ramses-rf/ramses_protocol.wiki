# **<span class="underline">The Evohome Project: How to communicate with Evohome</span>**

## Acknowledgements

This work builds upon the work by CrazyDiamond, Hydrogenetic and fullTalgoRythm. We're very grateful to them and the many other contributors.

## Disclaimer

This documentation has been developed by observing the messages sent
between the various Honeywell devices and is not supported or endorsed
in any way by Honeywell or Resideo. The use of this information to
control or monitor your home heating system is your own responsibility
although we not aware of any risk of damage to devices through the use
of these commands.

## Introduction

### Message Structure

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

The payload decode information shown in each command uses the Python
slices syntax i.e. \[start:stop\] where the first nibble (4 bits) is
numbered 0.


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

  "temperature": int(payload\[2:6\], 16) / 100 if payload\[2:6\] \!= "7FFF" else None

}

For a payload of "0607B6", this will give:

{
  "parent\_zone": "06",
  "temperature": 19.74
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
