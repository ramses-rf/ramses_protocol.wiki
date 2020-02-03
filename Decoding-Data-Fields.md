### Device ID
...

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

### Floats and Percentages
Floats are encoded as 1 bytes unsigned integers that must be converted to a float by divinging by 100. They have a precision of 0.01.

Percentages are encoded with a precision of 0.5. They are stored as floats from `00` to `C8`. The float value is halved to get the percentage.

```python
def _cent(seqx) -> float:
    return int(seqx, 16) / 100 
```
Note that some data fields can only be `00` (off/false, 0%) or `C8` (on/true, 100%).

### Strings
It appears all strings are encoded using standard ASCII using printable characters between 32 and 127.

```python
def _str(seqx) -> Optional[str]:  # printable
    _string = bytearray([x for x in bytearray.fromhex(seqx) if 31 < x < 128])
    return _string.decode() if _string else None
````

### Dates and Datetimes
Dates nd datetimes are stored in local time, using three distinct structures.

Dates are stored as 4-byte fields, and `FFFFFFFF` is an invalid date.

```python
def _date(seqx) -> Optional[str]:
    try:  # the seqx might be "FFFFFFFF"
        return dt(
            year=int(seqx[4:8], 16), month=int(seqx[2:4], 16), day=int(seqx[:2], 16)
        ).strftime("%Y-%m-%d")
    except ValueError:
        return None
```

