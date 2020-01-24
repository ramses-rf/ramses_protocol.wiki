<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return system information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><strong>RQ --- <em>HGI CTL</em> --:------ 10E0 001 00<br />
RP --- <em>CTL HGI</em> --:------ 10E0 038 000002FF0163FFFFFFFF000007D0010807DD45766F20436F6C6F720000000000000000000000</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

### Python Code

```python
def parser_10e0(payload, msg) -> Optional[dict]:  # device_info
    def _date(seqx) -> Optional[str]:
        try:  # the seqx might be "FFFFFFFF"
            return dt(
                year=int(seqx[4:8], 16), 
                month=int(seqx[2:4], 16), 
                day=int(seqx[:2], 16)
            ).strftime("%Y-%m-%d")
        except ValueError:
            return None

    assert len(payload) / 2 in [30, 38]  # a non-evohome seen with 30

    return {  # TODO: add version?
        "description": _str(payload[36:]),
        "date_1": _date(payload[20:28]),  # could be 'FFFFFFFF'
        "date_2": _date(payload[28:36]),
        "unknown_0": payload[:20],
    }
```
