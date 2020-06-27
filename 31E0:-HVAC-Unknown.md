> This code is not completely understood. Please add any information you have.

This packet is sent by HVAC equipment, including non-Honeywell kit. See the overview is at [`31D9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31D9:-HVAC-Unknown).

```
08:15:14.237 055  I --- 32:168090 30:082155 --:------ 31E0 004 00000000
17:43:43.842 060  I --- 32:168090 30:082155 --:------ 31E0 004 0000C800
```

### Payload Structure
This much _is_ known:
```python
def parser_31e0(payload) -> Optional[dict]:
    assert len(payload) == 4

    assert payload[:4] == "0000"
    assert payload[4:] in ("0000", "C800")

    return {
        "state_31e0": _bool(payload[4:6]),
        "unknown_0": payload[:4],
        "unknown_1": payload[6:],
    }
```

### Related Packets
* [`31D9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31D9:-HVAC-Unknown): HVAC Unknown (1/3)
* [`31DA`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31DA:-HVAC-Unknown): HVAC Unknown (2/3)
* [`31E0`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31E0:-HVAC-Unknown): HVAC Unknown (3/3)
