### Temperatures
Temperatures are generally stored as 2 bytes.  They are encoded as two's-complement numbers, so that negative number (e.g. outside temperature) can be stored:
```python
def _temp(seqx) -> Optional[float]:
    if seqx == "7FFF":
        return None
    temp = int(seqx, 16)
    return (temp if temp < 2 ** 15 else temp - 2 ** 16) / 100
```