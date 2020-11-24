Request or return device binding information.
```
045  I --- 10:067219 63:262142 --:------ 1FC9 006 003EF0290693

045  I --- 01:078710 --:------ 01:078710 1FC9 024 FC0008053376FC3150053376FB3150053376FC1FC9053376

045  W --- 10:067219 01:078710 --:------ 1FC9 006 003EF0290693

045  I --- 01:078710 10:067219 --:------ 1FC9 006 00FFFF053376
```
| **Payload decode:** | To do |
| ------------------- | ----- |

### Sample Code
Using Python, the payload can be decoded as:
```python
def parser_1fc9(payload, msg) -> Optional[dict]:  # bind_device
    def _parser(seqx) -> dict:
        if seqx[:2] not in ["FB", "FC"]:
            assert int(seqx[:2], 16) <= 11
        return {
            "zone_idx" if int(payload[:2], 16) <= 11 else "domain": _id(payload[:2]),
            "command": COMMAND_MAP.get(seqx[2:6], f"unknown_{seqx[2:6]}"),
            "device_id": dev_hex_to_id(seqx[6:]),
        }
    assert len(payload) / 2 % 6 == 0
    return [_parser(payload[i : i + 12]) for i in range(0, len(payload), 12)]
```