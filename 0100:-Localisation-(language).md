In this pair of packets, a TRV has had it's language set to **de** (German) by the user and so sent an `RQ`.  The controller has forced it back to **en** (English) via an `RP`.
```text
045 RQ --- 04:056057 01:145038 --:------ 0100 005 006465FFFF
047 RP --- 01:145038 04:056057 --:------ 0100 005 00656EFFFF
```

The language codes appear to be [ISO 639](https://www.loc.gov/standards/iso639-2/php/code_list.php)-compatible.

| **Payload decode:** | To do |
| ------------------- | ----- |

### Sample Code
Using Python, the payload can be decoded as:
```python
from curses.ascii import isprint

def _str(seqx) -> Optional[str]:
    _string = bytearray([x for x in bytearray.fromhex(seqx) if x < 128 and isprint(x)])
    return _string.decode() if _string else None

def parser_0100(payload, msg) -> Optional[dict]:
    assert len(payload) / 2 == 5  # len(RQ) = 5 too
    assert payload[:2] == "00"
    assert payload[6:] == "FFFF"

    return {
        "language": _str(payload[2:6])
    }
```

### Notes
The Controller has a language setting.

There's also a setting in the TRVs where you can set the language; if it is changed, the controller will overrule it later on. 

In both cases it looks like there's only a selection between about 5 languages, and no sublanguage (e.g. en-ca, fr-ca), although it appears there's a space for it inside the payload segment. 