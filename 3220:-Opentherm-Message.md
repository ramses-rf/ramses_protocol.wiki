| Description: | Request or return opentherm values from the boiler via an opentherm bridge |
|:--|:--|
|<strong>Examples:|<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000050000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C00500FF
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000110000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C0110000
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000120000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0040120100
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0080130000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0070130000
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 0080190000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C0194280
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 00801A0000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00701A0000
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 00801C0000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C01C3C80
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 0080730000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0070730000


| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Flag                | \[2:4\]  | Unknown)                              |
| Parameter           | \[4:6\]  | Opentherm parameter                   |
| Value               | \[6:10\] | Value (for f8.8 values divide by 256) |

### Python Code
```python
def parser_3220(payload, msg) -> Optional[dict]:  # opentherm_3220?
    assert len(payload) / 2 == 5
    assert payload[:2] == "00"

    ot_msg_id = str(int(payload[4:6], 16))
    assert ot_msg_id in OPENTHERM_MSG["messages"]

    if msg.verb == "RQ":
        assert payload[2:4] in ["00", "80"]

        return {
            "unknown_0": payload[2:4],
            "parameter": OPENTHERM_MSG["messages"][ot_msg_id]["en"],
        }

    assert payload[2:4] in ["40", "70", "C0", "F0"]

    if OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "f8.8":
        ot_msg_value = int(payload[6:], 16)
        ot_msg_value = 0x10000 - ot_msg_value if ot_msg_value > 0x7FFF else ot_msg_value
        ot_msg_value /= 256

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "u8":
        ot_msg_value = int(payload[6:], 16)

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "s8":
        ot_msg_value = int(payload[6:], 16)
        ot_msg_value = 0x100 - ot_msg_value if ot_msg_value > 0x7F else ot_msg_value

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "u16":
        ot_msg_value = int(payload[6:], 16)

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "s16":
        ot_msg_value = int(payload[6:], 16)
        ot_msg_value = 0x10000 - ot_msg_value if ot_msg_value > 0x7FFF else ot_msg_value

    elif OPENTHERM_MSG["messages"][ot_msg_id]["val"] == "flag8":
        ot_msg_value = payload[6:]

    else:
        ot_msg_value = payload[6:]

    return {
        "unknown_0": payload[2:4],
        "parameter": OPENTHERM_MSG["messages"][ot_msg_id]["en"],
        "value": ot_msg_value,
        "value_raw": payload[6:],
        "value_type": OPENTHERM_MSG["messages"][ot_msg_id]["val"],
    }
```

see: https://www.domoticaforum.eu/uploaded/Ard%20M/Opentherm%20Protocol%20v2-2.pdf