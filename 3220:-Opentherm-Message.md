Opentherm messages are regularly exchanged between the controller and the Opentherm Bridge (R8810A1018).

```
060 RQ --- 01:187666 10:138822 --:------ 3220 005 0000120000
058 RP --- 10:138822 01:187666 --:------ 3220 005 00401201EE
060 RQ --- 01:187666 10:138822 --:------ 3220 005 0080130000
058 RP --- 10:138822 01:187666 --:------ 3220 005 00C0192300
```

They are always 5 bytes long.


| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| unused | \[0:2\]  | Always 0, unused?       |
| unknown_0              | \[2:4\]  | unknown flage                              |
| parameter_name      | \[4:6\]  | Opentherm parameter                   |
| parameter_value     | \[6:10\] | Value  |

### Python Code
```python
def parser_3220(payload, msg) -> Optional[dict]:  # opentherm_3220?
    assert len(payload) / 2 == 5
    assert payload[:2] == "00"

    ot_msg_id = str(int(payload[4:6], 16))
    # assert ot_msg_id in OPENTHERM_MSG["messages"]

    if ot_msg_id not in OPENTHERM_MSG["messages"]:
        return {
            "parameter_raw": ot_msg_id,
            "value_raw": payload[6:],
            "unknown_0": payload[2:4],
        }

    if msg.verb == "RQ":
        assert payload[2:4] in ["00", "80"]

        return {
            "parameter": OPENTHERM_MSG["messages"][ot_msg_id]["en"],
            "unknown_0": payload[2:4],
        }

    assert payload[2:4] in ["40", "70", "C0", "F0"]

    if OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "f8.8":
        print(payload[6:8], payload[8:10])
        ot_msg_value = _get_f8_8(payload[6:8], payload[8:10])

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "u8":
        ot_msg_value = _get_u8(payload[8:10])

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "s8":
        ot_msg_value = _get_s8(payload[8:10])

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "u16":
        ot_msg_value = _get_u16(payload[6:8], payload[8:10])

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "s16":
        ot_msg_value = _get_s16(payload[6:8], payload[8:10])

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "flag8":
        ot_msg_value = _get_flag8(payload[8:10])

    else:
        ot_msg_value = payload[6:]

    return {
        "parameter": OPENTHERM_MSG["messages"][ot_msg_id]["en"],
        "value": ot_msg_value,
        "value_raw": payload[6:],
        "value_type": OPENTHERM_MSG["messages"][ot_msg_id]["val"],
        "unknown_0": payload[2:4],
    }
```

see: https://www.domoticaforum.eu/uploaded/Ard%20M/Opentherm%20Protocol%20v2-2.pdf

The helper functions are:
```python
def _get_flag8(byte) -> list:
    """Split a byte (as a str) into a list of 8 bits (1/0)."""
    ret = [0] * 8
    byte = bytes.fromhex(byte)[0]
    for i in range(0, 8):
        ret[i] = (byte & 1)
        byte = byte >> 1
    return ret


def _get_u8(byte) -> int:
    """Convert a byte (as a str) into an unsigned int."""
    return struct.unpack('>B', bytes.fromhex(byte))[0]


def _get_s8(byte) -> int:
    """Convert a byte (as a str) into a signed int."""
    return struct.unpack('>b', bytes.fromhex(byte))[0]


def _get_f8_8(msb, lsb) -> float:
    """Convert 2 bytes (as strs) into an OpenTherm f8_8 (float) value."""
    return float(_get_s16(msb, lsb) / 256)


def _get_u16(msb, lsb) -> int:
    """Convert 2 bytes (as strs) into an unsigned int."""
    buf = struct.pack('>BB', _get_u8(msb), _get_u8(lsb))
    return int(struct.unpack('>H', buf)[0])


def _get_s16(msb, lsb) -> int:
    """Convert 2 bytes (as strs) into a signed int."""
    buf = struct.pack('>bB', _get_s8(msb), _get_u8(lsb))
    return int(struct.unpack('>h', buf)[0])
```