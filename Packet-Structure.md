The first step of processing a packet is to determine is a packet is valid. Only then is it worth decoding the payload.

The elements of message (received) packets and command (sent) packets include the following fields, represented here as [regex](https://en.wikipedia.org/wiki/Regular_expression) expressions (using Python):
```python
a = "(-{3}|\d{3})"             # RSSI value or sequence number
b = "( I|RP|RQ| W)"            # packet type (note the space before the I, W)
c = "(-{2}:-{6}|\d{2}:\d{6})"  # device Id (each packet has three)
d = "[0-9A-F]{4}"              # command code
e = "\d{3}"                    # payload length, in bytes
f = "([0-9A-F]{2})+"           # payload, 1-48 bytes in length
```

### Messages
The packet structure for messages is:
```python
MESSAGE_REGEX = re.compile(f"^{a} {b} {a} {c} {c} {c} {d} {e} {f}$")
```

Thus, an example of packet validation could be:
```python
if not MESSAGE_REGEX.match(raw_packet):
    raise ValueError(f"Packet structure is not valid, >> {raw_packet} <<")

if len(raw_packet[50:]) != 2 * int(raw_packet[46:49]):
    raise ValueError(f"Packet payload length is incorrect, >> {raw_packet} <<")

if int(raw_packet[46:49]) > 48:
    raise ValueError(f"Packet payload length excessive, >> {raw_packet} <<"t)
```

### Commands
The packet structure for commands should be:
```python
COMMAND_REGEX = re.compile(f"^{b} {a} {c} {c} {c} {d} {e} {f}$")
```
Sent packets do not have a RSSI field. Note that for commands useful types (field `{b}`, above) are probably restricted to `RQ` and ` W`.

## Device Identifiers

Valid packets have three address fields that may contain a device ID and have a structure of their own, for example: `12:123456` and `18:105324`.  

Packets are invariably from (sent by) the device that is in the first address field (the only known exception to this is for non-evohome devices).

Packets are usually to (sent to) the device in the third address field.  For announcements, the 3rd address will match the 1st, for example, here are the packets send by a controller every sync interval:
```
045  I --- 01:145038 --:------ 01:145038 1F09 003 FF073F
045  I --- 01:145038 --:------ 01:145038 2309 024 0007D00107D002079E03073A04079E0506D606073A0801F4
045  I --- 01:145038 --:------ 01:145038 30C9 021 0007DF01080B0207D10307660407550508100608AB
```

There are special device ids, such as `--:------` and `63:262142` (aka `7FFFFF`).
```
049  I --- 30:082155 63:262142 --:------ 10E0 038 000001C90011006CFEFFFFFFFFFF090907E0425244472D30324A415330310000000000000000
053  I --- 04:189082 63:262142 --:------ 1FC9 006 0030C912E29A
```

Device identifiers may also appear in payloads, although they will appear in a completely different format, for example: `3C6FA9` and `06368E`. An evohome controller's id can be obtained through its user interface and will be in this format.

There are known algorithms for converting between the two types of device id (see below). 

### Device Types
In the standard device id format, the two digits before the colon (**`:`**) represent the device type.

```python
DEVICE_MAP = {
    "01": "CTL",  # Controller
    "02": "UFH",  # Underfloor heating (HCC80, HCE80)
    "04": "TRV",  # Thermostatic radiator valve (HR80, HR91, HR92)
    "07": "DHW",  # DHW sensor (CS92)
    "10": "OTB",  # OpenTherm bridge (R8810)
    "12": "THM",  # Thermostat with setpoint schedule control (DTS92E)
    "13": "BDR",  # Wireless relay box (BDR91)
    "18": "HGI",  # Honeywell Gateway Interface (HGI80, HGS80)
    "30": "GWY",  # Gateway (RFG100)
    "34": "STA",  # Thermostat with/without setpoint control (T87RF)
}
```

Other device types have been seen (22, 32), but are not yet well understood.


### Device Number to ID

```python
def dev_hex_to_id(device_hex: str, friendly_id=False) -> str:
    """Convert (say) '06368E' to '01:145038' (or 'CTL:145038')."""
    if not device_hex:
        return f"{'':9}" if friendly_id else "--:------"
    dev_type = f"{(int(device_hex, 16) & 0xFC0000) >> 18:02d}"
    if friendly_id:
        dev_type = DEVICE_MAP.get(dev_type, f"{dev_type:<3}")
    return f"{dev_type}:{_tmp & 0x03FFFF:06d}"
```

### Device ID to Number

```python
def dev_id_to_hex(device_id: str) -> str:
    """Convert (say) '01:145038' (or 'CTL:145038') to '06368E'."""
    if len(device_id) == 9:  # e.g. '01:123456'
        dev_type = device_id[:2]
        dev_number = device_id[3:]
    else:  # len(device_id) == 10, e.g. 'CTL:123456', or ' 63:123456'
        dev_type = DEVICE_LOOKUP.get(device_id[:3], device_id[1:3])
        dev_number = device_id[4:]
    return f"{(int(dev_type) << 18) + int(dev_number):0>6X}"  # drop preceding 0x
```

# Packet Type & Code

***RQ*** is an example of a message type and depending on the specific
message, this may be any of the following:  
***RQ =*** Request  
***RP =*** Response  
***I =*** Information  
***W =*** Write


# Payload

Each payload is decoded according to its packet type, code, and the sending device type to provide a message (e.g. 'set the system to away mode').

The payload is a sequence of hexadecimal bytes, with a maximum length of 48 (minimum length 1).  If the message will not fit into the payload, then additional packets are sent with the remaining portion of the message (e.g. codes 0x000A, 0x0404).

The first byte of a payload may contain an index value, such as a zone number (`00` to `0B`), a domain id (`F9`, `FA`, `FC`), or some other value. Beware, a value of `00` is not always for zone 0.

For some packets, usually from the controller, the payload may be an array of payloads, each with its own index value (see code 0x30C9).
```
045  I --- 01:145038 --:------ 01:145038 2309 018 00076C0107D002079E03073A0406D60506D6
```
where the payload, `00076C0107D00...`, can be shown as and array of 6 zone entries:
```
00-076C 01-07D0 02-079E 03-073A 04-06D6 05-06D6
```

The encoding of the payload varies greatly, according to the packet code.  Notably, it can contain device numbers, command codes, and ASCII characters.  Numbers (integers and floats) may be hexadecimal, integers, or even a sequence of bits.



WIP

The text ***"xxx"*** is the RSSI strength number field but it is not considered to be used by Evohome devices. 

The text ***"nnn"*** is a legacy message number field and this is not
usually used in messages between Evohome devices.  
  
***HGI*** and ***CTL*** are examples of labels used to represent
specific types of device IDs and ***"--:------"*** denotes a blank device
ID. All messages must contain 3 device IDs and at most, two of these may
be blank depending on the specific message. For your specific system
these labels must be replaced by actual device IDs.

The value ***"001"*** indicates the 3 digit length (in 16bit bytes) of
the final component of the message, its payload ***"00"*** in this
example. The payload contains various parameters related to the command
e.g. zone, temperature etc.


The payload decode information shown in each command uses the Python slices syntax i.e. \[start:stop\] where the first nibble (4 bits) is numbered 0.

