```text
045  I --- 32:168090 --:------ 32:168090 12A0 006 003207E703C2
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
