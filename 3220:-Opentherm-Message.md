OpenTherm messages are regularly exchanged between the controller and the OpenTherm Bridge (R8810A1018).

These packets are compliant with the OpenTherm standard, and so OpenTherm-specific decoding is not discussed in detail here. See, for example: https://www.domoticaforum.eu/uploaded/Ard%20M/Opentherm%20Protocol%20v2-2.pdf

```
060 RQ --- 01:187666 10:138822 --:------ 3220 005 0000120000
058 RP --- 10:138822 01:187666 --:------ 3220 005 00401201EE
060 RQ --- 01:187666 10:138822 --:------ 3220 005 0080130000
058 RP --- 10:138822 01:187666 --:------ 3220 005 00C0192300
```

### Payload Structure

All OpenTherm payloads are 5 bytes long.

| Field |    Size      |       Description                                |
| ------------------- | -------- | ------------------------------------- |
| unused      | \[0:2\]  | Always 0x00       |
| msg_type    | \[2:4\]  | Message type, includes parity check    |
| data_id     | \[4:6\]  | Message identifier      |
| data_value  | \[6:10\] | Parameter value(s)  |

The `msg_type` will indicate the _direction_ of the message (master-to-slave, or slave-to-master) and whether it is a read/write request, or a response to such. It includes a 1-bit parity check of the remaining message.

The most significant bit is the parity bit, and the next 3 bits are used for the message type. The 4 least significant bits should be 0 (this is true for OT v2.2, but is unknown for later versions of the protocol).

The `data_id` (and `msg_type`) will indicate how to process the `data_value`.  Note the value field could be 1 two-byte data structure, or 2 one-byte data structures called `HB` (high byte) and `LB` (low byte).

The data could be signed or unsigned integers, floats, or bit masks: refer to the protocol reference for more detail.

### Python Code
```python
def parser_3220(payload, msg) -> Optional[dict]:  # opentherm_msg
    assert len(payload) / 2 == 5
    assert payload[:2] == "00"

    # these are OpenTherm-specific assertions, first check parity bit
    assert int(payload[2:4], 16) // 0x80 == parity(int(payload[2:], 16) & 0x7FFFFFFF)

    ot_msg_type = int(payload[2:4], 16) & 0x70
    assert ot_msg_type in OPENTHERM_MSG_TYPES  # is it a known msg type

    assert int(payload[2:4], 16) & 0x0F == 0  # valid for v2.2 of the protocol

    ot_msg_id = int(payload[4:6], 16)
    assert str(ot_msg_id) in OPENTHERM_MESSAGES

    ...

```


### Other Python Code
```python
OPENTHERM_MSG_TYPES = {
      0: "Read-Data",       # 0bx000xxxx
     16: "Write-Data",      # 0bx001xxxx
     32: "Invalid-Data",    # 0bx010xxxx
     48: "-reserved-",      # 0bx011xxxx
     64: "Read-Ack",        # 0bx100xxxx
     80: "Write-Ack",       # 0bx101xxxx
     96: "Data-Invalid",    # 0bx110xxxx
    112: "Unknown-DataId",  # 0bx111xxxx
}

def parity(x: int) -> int:
    shiftamount = 1
    while x >> shiftamount:
        x ^= x >> shiftamount
        shiftamount <<= 1
    return x & 1
```
