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
| unused | \[0:2\]  | Always 0x00       |
| msg_type              | \[2:4\]  | Message type, includes parity check    |
| data_id    | \[4:6\]  |Message identifier      |
| data_value     | \[6:10\] | Parameter value(s)  |

Note the value field could be 1 two-byte data structure, or 2 one-byte data structures called HB (high byte) and LB (low bye).

### Python Code
```python
def parser_3220(payload, msg) -> Optional[dict]:  # opentherm_3220?
    assert len(payload) / 2 == 5
    assert payload[:2] == "00"

    ot_msg_id = str(int(payload[4:6], 16))
    # assert ot_msg_id in OPENTHERM_MSG["messages"]

    if ot_msg_id not in OPENTHERM_MSG["messages"]:
        return {
            "param_id": ot_msg_id,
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
        "param_id": ot_msg_id,
        "param_desc": OPENTHERM_MSG["messages"][ot_msg_id]["en"],
        "value": ot_msg_value,
        "value_raw": payload[6:],
        "value_type": OPENTHERM_MSG["messages"][ot_msg_id]["val"],
        "unknown_0": payload[2:4],
    }
```

see: https://www.domoticaforum.eu/uploaded/Ard%20M/Opentherm%20Protocol%20v2-2.pdf
