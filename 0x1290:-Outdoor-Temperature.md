```text
RQ --- 18:000730 01:123456 --:------ 1290 001 00
RP --- 01:123456 18:000730 --:------ 1290 003 003E22
```

An evohome controller will respond to a `RQ` / `1290`, but teh values don't make sense (below it's -147C outside).
```
2020-01-19T23:50:49.395965 095 RQ --- 18:013393 01:145038 --:------ 1290 001 00
2020-01-19T23:50:49.400892 045 RP --- 01:145038 18:013393 --:------ 1290 003 00BA37
2020-01-19T23:51:07.179851 095 RQ --- 18:013393 01:145038 --:------ 1290 001 FF
2020-01-19T23:51:07.184249 045 RP --- 01:145038 18:013393 --:------ 1290 003 FFBBBB
2020-01-19T23:51:11.743846 095 RQ --- 18:013393 01:145038 --:------ 1290 001 00
2020-01-19T23:51:11.748227 045 RP --- 01:145038 18:013393 --:------ 1290 003 00BABB
2020-01-19T23:51:21.044842 095 RQ --- 18:013393 01:145038 --:------ 1290 001 FF
2020-01-19T23:51:21.049347 045 RP --- 01:145038 18:013393 --:------ 1290 003 FFBB77
```

### Payload Structure

| segment | size  | contents  |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | current temperature (degrees C) * 100       |

If outside temperature is less than zero, it will be a two's complement number. 

If the segment is `7FFF`, then the temperature is unknown.

### Sample Code
Using Python, the payload can be decoded as:
```python
def _temp(seqx) -> Optional[float]:
    if seqx == "7FFF":
        return None
    temp = int(seqx, 16)
    return (temp if temp < 2 ** 15 else temp - 2 ** 16) / 100

def parser_1290(payload) -> dict:
    assert payload[:2] == "00"

    return {"temperature": _temp(payload[2:])}
```

### Related Packets
* [`0x0002`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/External-Sensor:-0x0002): Outside Sensor
