Boiler/relay control configuration.

```
000 I --- TRV --:------ <em>TRV</em> 1100 008 00180400007FFF01</strong></p>
000 I --- CTL --:------ <em>CTL</em> 1100 008 FC180400007FFF01</strong></p>
000 I --- THM --:------ <em>THM</em> 1100 008 000C0404FF009601</strong></p>
000 I --- --:------ --:------ <em>THM</em> 1100 005 0018040400</strong></p></td>
```

This packet has two lengths - evohome seems to use 5 bytes, and related systems (e.g. a DTS92 connected directly to a BDR91A) use 8 bytes.

### Payload Structure

| segment | size |    description   |
| ----------------------- | --------- | -------------------------------- |
| domain_id               | \[0:2\]   | 0xFC=boiler, otherwise 0x00      |
| cycle_rate              | \[2:4\]   | cycles/hour * 4                  |
| minimum_on_time         | \[4:6\]   | minimum on time, minutes * 4     |
| minimum_off_time        | \[6:8\]   | minimum off time, minutes * 4    |
| unknown                 | \[8:10\]  | optional, always 0x01 ?          |
| proportional_band_width | \[10:14\] | optional, degrees C * 100        |
| unknown                 | \[14:16\] | optional, always 0x01 ?          |

### Sample Code
```python
def parser_1100(payload, msg) -> Optional[dict]:  # boiler_params (domain/zone/device)
    assert len(payload) / 2 in [5, 8]
    assert payload[:2] in ["00", "FC"]
    assert payload[2:4] in ["0C", "18", "24", "30"]
    assert payload[4:6] in ["04", "08", "0C", "10", "14"]
    assert payload[6:8] in ["00", "04", "08", "0C", "10", "14"]
    assert payload[8:10] in ["00", "FF"]

    def _parser(seqx) -> dict:
        return {
            "cycle_rate": int(payload[2:4], 16) / 4,  # in cycles/hour
            "minimum_on_time": int(payload[4:6], 16) / 4,  # in minutes
            "minimum_off_time": int(payload[6:8], 16) / 4,  # in minutes
            "unknown_0": payload[8:10],  # always 00, FF?
        }

    if len(payload) / 2 == 5:
        return _parser(payload)

    assert payload[14:] == "01"
    return {
        **_parser(payload[:10]),
        "proportional_band_width": _cent(payload[10:14]),  # in degrees C
        "unknown_1": payload[14:],  # always 01?
    }
```
