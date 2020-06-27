> This code is not completely understood. Please add any information you have.

```
08:58:14.264 079  I --- 20:016443 --:------ 20:016443 31DA 029 00EF007FFFEFEF7FFF7FFF7FFF7FFFF000EF0101000000EFEF7FFF7FFF
18:17:22.868 069  I --- 30:082155 --:------ 30:082155 31DA 029 21EF007FFF29EF7FFF7FFF7FFF7FFF0002EF18FFFF000000EF7FFF7FFF
```

### Payload Structure
This much _is_ known:
```python
def parser_31e0(payload, msg) -> Optional[dict]:
    assert msg.len == 4
    assert payload[:4] == "0000"  # domain?
    assert payload[4:] in ("0000", "C800")

    return {
        "state_31e0": _bool(payload[4:6]),
        "unknown_0": payload[:4],
        "unknown_1": payload[6:],
    }
```
