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
Floats are encoded as 1 or 2-byte unsigned integers that must be converted to a float by dividing by 100; thus, they have a precision of 0.01. Invalid values are encoded as `FF`, `7F` or `7FFF`.

Some percentages are encoded with a precision of 0.5 (i.e. half a percent, 0.005). They are stored as unsigned integers from `00` to `C8` ('normal' percentages are to `64`) and must be halved to get the percentage.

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
Dates and datetimes are stored in local time, using three distinct structures. Note that packets `0404` (schedule) and `0418` (system fault) both use unique schemes for encoding datetimes.

Dates (no time) are stored as 4-byte fields, and `FFFFFFFF` is an invalid date.

```python
def _date(seqx) -> Optional[str]:
    try:  # the seqx might be "FFFFFFFF"
        return dt(
            year=int(seqx[4:8], 16), month=int(seqx[2:4], 16), day=int(seqx[:2], 16)
        ).strftime("%Y-%m-%d")
    except ValueError:
        return None
```
These are used by `10E0` packets.

Datetimes can be stored without seconds (6 bytes) or with seconds (7 bytes).
```python
def _datetime(seqx) -> str:
    if len(seqx) / 2 == 6:
        seqx = f"00{seqx}"
    return dt(
        year=int(seqx[10:14], 16),
        month=int(seqx[8:10], 16),
        day=int(seqx[6:8], 16),
        hour=int(seqx[4:6], 16) & 0b11111,  # 1st 3 bits: DayOfWeek
        minute=int(seqx[2:4], 16),
        second=int(seqx[:2], 16),
    ).strftime("%Y-%m-%d %H:%M:%S")
```
The shorter 6-byte version is used by the 'mode' packets: `1F41` (DHW mode), `2349` (zone mode), and `2E04` (system mode). The longer 7-bytes version (which contains seconds) is used by `313F` (sync datetime)

Thus, `00141B0A07E3` becomes 2019-10-27 20:00:00, and `0400041C0A07E3` becomes 2019-10-28 04:00:04.
