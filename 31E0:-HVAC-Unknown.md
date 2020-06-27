> This code is not completely understood. Please add any information you have.

```
18:15:14.237 055  I --- 32:168090 30:082155 --:------ 31E0 004 00000000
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
