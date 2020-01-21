<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return localisation information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0100 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0100 005 00656EFFFF</strong></p></td>
</tr>
</tbody>
</table>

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