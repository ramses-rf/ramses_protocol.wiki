<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request and return fault log entries from the controller</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td>--- <strong>RQ --- <em>HGI CTL</em> --:------ 0418 003 000000<br />
--- RP --- <em>CTL HGI</em> --:------ 0418 022 000000B0040201000000C29393117FFFFF7000139B30<br />
---  I --- <em>CTL --:------ CTL</em> 0418 022 004000B0040000000000B5139E9B7FFFFF7000000001</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                         |
| ------------------- | --------- | ----------------------- |
| Unknown             | \[0:2\]   | 00 Unknown              |
| Entry Type          | \[2:4\]   | (00=Fault,0x40=Restore) |
| Entry Number        | \[4:6\]   | Fault log entry number  |
| Unknown          | \[6:8\]  | fixed value 0xB0       |
| Error Type          | \[8:10\]  | e.g. 0x04 Battery Low, 0x06 Comms Fault       |
| Zone/Device         | \[10:12\] | (0-0xA, 0xFC etc)       |
| Device Type         | \[12:14\] | (0x04=Actuator,0x01=Sensor)   |
| Unknown             | \[14:18\] |                         |
| Date Time           | \[18:30\] |                         |
| Unknown             | \[30:38\] | fixed value 0xFFFF7000  |
| Device ID           | \[38:44\] |                         |


Date Time Stamp conversion from Hex to Readable.
```python
return dt(
    year=(_seqx & 0b1111111 << 24) >> 24,
    month=(_seqx & 0b1111 << 36) >> 36,
    day=(_seqx & 0b11111 << 31) >> 31,
    hour=(_seqx & 0b11111 << 19) >> 19,
    minute=(_seqx & 0b111111 << 13) >> 13,
    second=(_seqx & 0b111111 << 7) >> 7,
).strftime("%Y-%m-%d %H:%M:%S")
```
When: _seqx = int(payload[18:30], 16)

### Python Code
```python
def parser_0418(payload, msg) -> Optional[dict]:  # system_fault - WIP
    def _timestamp(seqx):
        _seqx = int(seqx, 16)
        return dt(
            year=(_seqx & 0b1111111 << 24) >> 24,
            month=(_seqx & 0b1111 << 36) >> 36,
            day=(_seqx & 0b11111 << 31) >> 31,
            hour=(_seqx & 0b11111 << 19) >> 19,
            minute=(_seqx & 0b111111 << 13) >> 13,
            second=(_seqx & 0b111111 << 7) >> 7,
        ).strftime("%Y-%m-%d %H:%M:%S")
    #
    if payload == "000000B0000000000000000000007FFFFF7000000000":
        return {"log_idx": None}  # a null log entry
    #
    # assert msg.verb in [" I", "RP"]
    assert len(payload) / 2 == 22
    #
    assert payload[:2] == "00"
    assert payload[2:4] in ["00", "40"]
    assert 0 <= int(payload[4:6], 16) <= 63  # TODO: upper limit is?
    assert payload[6:8] == "B0"
    assert 0 <= int(payload[10:12], 16) <= 11 or payload[10:12] in ["FA"]
    # assert payload[12:14] in ["01", "04"]
    assert payload[14:18] == "0000"
    assert payload[28:38] in ["7FFFFF7000", "FFFFFF7000"]
    #
    attrs = {
        "log_idx": payload[4:6],  # is "00" for null entry
        "state": {"00": "Fault  ", "40": "Restore"}.get(payload[2:4]),
        "timestamp": _timestamp(payload[18:30]),
        "device_id": dev_hex_to_id(payload[38:]),  # is "00:000001/2 for CTL?
        "zone_idx" if 0 <= int(payload[10:12], 16) <= 11 else "domain_id": payload[10:12],
        "device_type": {"01": "Sensor", "04": "Actuator"}.get(payload[12:14], payload[12:14]),
        "error_type": {"04": "BatteryLow", "06": "CommsFault"}.get(payload[8:10], payload[8:10]),
        "unknown_0": payload[:2],
        "unknown_1": payload[6:8],
        "unknown_2": payload[14:18],
        "unknown_3": payload[30:38],
    }
    return attrs
```