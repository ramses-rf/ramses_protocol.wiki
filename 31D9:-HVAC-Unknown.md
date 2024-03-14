> This code is not completely understood. Please add any information you have.

This packet is sent by HVAC equipment, including non-Honeywell kit. 

This is a Nuaire Drimaster ECO positive input ventilation unit (described as 'BRDG-02JAS01' by its `10E0` packet), every 30 minutes:
```
17:26:29.627 060  I 041 30:082155 --:------ 30:082155 31D9 017 2100FF0000000000000000000000000000
17:56:02.664 063  I 042 30:082155 --:------ 30:082155 31D9 017 2100FF0000000000000000000000000000
18:25:35.701 062  I 043 30:082155 --:------ 30:082155 31D9 017 2100FF0000000000000000000000000000
```
... and this is an unknown unit, likely a Itho ventilation unit, every 10 minutes (a 'CVE-RF' by its `10E0`):
```
09:58:42.958 078  I 217 20:016443 --:------ 20:016443 31D9 017 0006010020202020202020202020202000
10:08:45.873 075  I 218 20:016443 --:------ 20:016443 31D9 017 0006010020202020202020202020202000
10:18:48.585 079  I 219 20:016443 --:------ 20:016443 31D9 017 0006010020202020202020202020202000
```
... and finally (no `10E0`):
```
10:33:32.166 094  I 061 37:029632 --:------ 37:029632 31D9 017 0006010020202020202020202020202000
10:53:28.850 094  I 063 37:029632 --:------ 37:029632 31D9 017 0006010020202020202020202020202000
```
Notice the use of a sequence number.  The third example is missing the middle packet, as indicated by the sequence number.

### Payload Structure
This much _is_ known:
```python
def parser_31d9(payload) -> Optional[dict]:
    assert len(payload) == 17

    assert payload[2:4] in ("00", "06")
    assert payload[4:6] in ("01", "FF")
    assert payload[6:8] == "00"
    assert payload[8:32] in ("00" * 12, "20" * 12)

    return {
        **_idx(payload[:2], msg),
        "percent_1": _percent(payload[4:6]),
        "unknown_0": payload[2:4],
        "unknown_2": payload[6:8],
        "unknown_3": payload[8:32],
        "unknown_4": payload[32:],
    }
```

### Related Packets
* [`31D9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31D9:-HVAC-Unknown): HVAC Unknown (1/3)
* [`31DA`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31DA:-HVAC-Unknown): HVAC Unknown (2/3)
* [`31E0`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/31E0:-HVAC-Unknown): HVAC Unknown (3/3)
