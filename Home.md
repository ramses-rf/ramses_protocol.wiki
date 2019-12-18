# **<span class="underline">The Evohome Project: How to communicate with Evohome</span>**

Honeywell evohome CH/DHW systems utilize a RF protocol called RAMSES II. 

Using easily-obtained, relatively inexpensive hardware, this RF traffic can be harvested for useful information, and there is also means to inject commands into the network.

Other systems, including non-Honeywell systems, also use this protocol, or a similar/older protocol called the residential network protocol - YMMV.

This wiki's purpose is to document the data structures and protocols of RAMSES II.

## Introduction
This is a sequence of packets sent over the RF network:
```
045  I --- 01:145038 --:------ 01:145038 2309 018 00076C0107D002073A03079E0406D60506D6
045  I --- 01:145038 --:------ 01:145038 30C9 018 0008310107FD02076503077D04075C050758
045  I --- 04:056057 --:------ 04:056057 30C9 003 000748
053  I --- 30:082155 --:------ 30:082155 1F09 003 000537
055 RQ --- 07:045960 01:145038 --:------ 10A0 006 0013740003E4
045 RP --- 01:145038 07:045960 --:------ 10A0 006 0013880003E8
045  I --- 12:010740 --:------ 12:010740 0008 002 00BE
045  I --- 04:056057 --:------ 01:145038 3150 002 0326
045  I --- 34:064023 --:------ 34:064023 3120 007 0070B0000000FF
```

### Message Structure

The example messages are displayed using the following format:

***xxx RQ nnn --:------ --:------ --:------ 0002 001 00***

***xxx RQ nnn *HGI* *CTL* --:------ 0002 001 00***

***RQ*** is an example of a message type and depending on the specific
message, this may be any of the following:  
***RQ =*** Request  
***RP =*** Response  
***I =*** Information  
***W =*** Write

The text ***"xxx"*** is the RSSI strength number field but it is not considered to be used by Evohome devices. 

The text ***"nnn"*** is a legacy message number field and this is not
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

The value ***"0002"*** is the 4 character hex command part of the message and the bulk of
the information presented in this guide covers the different commands
available. 

The value ***"001"*** indicates the 3 digit length (in 16bit bytes) of
the final component of the message, its payload ***"00"*** in this
example. The payload contains various parameters related to the command
e.g. zone, temperature etc.

## Command Reference

The payload decode information shown in each command uses the Python
slices syntax i.e. \[start:stop\] where the first nibble (4 bits) is
numbered 0.

## Device communication details

This section is intended to describe the messages sent or received by
specific types of device.

## Serial Devices 

There are several 868Mhz USB devices which may be used to interface with
an Evohome system:

  - Honeywell HGI80 (Note: in order to send messages using this device
    the specific device ID **18:000730** must be used and hence it is
    unable to emulate messages from other devices)

  - NanoCUL (add list of firmware links)

  - In-circuit Signalduino (modified firmware to be published)

  - Seeedstudio RFBee (firmware to be published)

  - Others?

## Acknowledgements

This work builds upon the work by CrazyDiamond, Hydrogenetic and fullTalgoRythm. We're very grateful to them and the many other contributors.

## Disclaimer

This documentation has been developed by observing the messages sent
between the various Honeywell devices and is not supported or endorsed
in any way by Honeywell or Resideo. The use of this information to
control or monitor your home heating system is your own responsibility
although we not aware of any risk of damage to devices through the use
of these commands.
