```text
RQ --- 18:000730 01:123456 --:------ 1290 001 00
RP --- 01:123456 18:000730 --:------ 1290 003 003E22
```
### Payload Structure

| segment | size  | contents  |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| xxx | \[2:\] |      |


### Sample Code
Using Python, the payload can be decoded as:
```python
def parser_12a0(payload, msg) -> Optional[dict]:  # indoor_humidity (Nuaire RH sensor)
    assert len(payload) / 2 == 6
    assert payload[:2] == "00"

    return {
        "relative_humidity": int(payload[2:4]) / 100,
        "temperature": int(payload[4:8]) / 100,
        "dewpoint_temp": int(payload[8:12]) / 100,
    }
```

### Related Packets
* [`0x1280`](): Outdoor Humidity
