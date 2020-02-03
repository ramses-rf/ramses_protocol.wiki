<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the battery level information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><strong>I --- <em>TRV</em> --:------ <em>CTL</em> 1060 003 016401<br />
I --- <em>TRV</em> --:------ <em>CTL</em> 1060 003 00FF00</strong></td>
</tr>
</tbody>
</table>

### Payload Structure

| segment | size        |   description                                                                        |
| ------------------- | ------- | ------------------------------------------------------------------------- |
| Zone/Device         | \[0:2\] | Zone (0-11) or Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Level               | \[2:4\] | Battery level % = (0 - 200) / 2                                            |
| Unknown             | \[4:6\] | 0 or 1. Legacy Devices only report 0x01 = OK, 0x00 = Low                   |

### Sample Code
```python
def parser_1060(payload) -> Optional[dict]:
    assert len(payload) / 2 == 3
    assert payload[4:6] in ["00", "01"]

    return {
        "battery_level": None if payload[2:4] == "FF" else _cent(payload[2:4]) / 2,
        "battery_low": payload[4:] == "00",
    }
```
