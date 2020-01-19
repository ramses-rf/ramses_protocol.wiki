<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Unknown</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 1290 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 1290 003 003E22</strong></p></td>
</tr>
</tbody>
</table>

### Payload Structure

| segment | size  | contents  |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | current temperature (degrees C) * 100       |

Note that the temperature could be less than zero, and will be a two's complement number. If the segment is `7FFF`, then the temperature is unknown.

### Sample Code
Using Python, the payload can be decoded as:
```python
def _temp(seqx) -> Optional[float]:
    "Temperatures are two's complement numbers."
    if seqx != "7FFF":
        return None
    temp = int(seqx, 16)
    return (temp if temp < 2**15 else 2**16 - temp) / 100

def parser_1290(payload) -> dict:
    assert payload[:2] == "00"

    return {"temperature": _temp(payload[2:])}
```

### Related Packets
* [`0x0002`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/External-Sensor:-0x0002): Outside Sensor
