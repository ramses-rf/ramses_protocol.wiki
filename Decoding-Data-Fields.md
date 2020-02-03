### Device ID
Temperatures and setpoints are  encoded as degrees Celsius to two decimal places.

### Temperatures
Temperatures and setpoints are  encoded as degrees Celsius to two decimal places.

They are stored as 2 byte, two's-complement numbers, so that negative numbers (e.g. outside temperature) can be stored. If the temperature is not known or invalid, it is stored as `7FFF`.

```python
def _temp(seqx) -> Optional[float]:
    if seqx == "7FFF":
        return None
    temp = int(seqx, 16)
    return (temp if temp < 2 ** 15 else temp - 2 ** 16) / 100
```

Thus, `07DC` becomes 20.12 °C, and `FDDC` becomes -5.48 °C.

### Floats

```python
def _cent(seqx) -> float:
    return int(seqx, 16) / 100
```

### Strings
It appears all strings are encoded using standard ASCII.

```python
def _str(seqx) -> Optional[str]:  # printable
    _string = bytearray([x for x in bytearray.fromhex(seqx) if 31 < x < 128])
    return _string.decode() if _string else None
````

### Dates
Dates are stored in local time, using three distinct structures.

