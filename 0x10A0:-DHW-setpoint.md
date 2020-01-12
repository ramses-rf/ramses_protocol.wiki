A DHW sensor (CS92 Wireless Cylinder Thermostat) will periodically send `1260` packets to the controller `RQ`ing the DHW setpoint:
```
061 RQ --- 07:045960 01:145038 --:------ 10A0 006 0013740003E4
049 RP --- 01:145038 07:045960 --:------ 10A0 006 0013880003E8
```

These `RQ` packets are sent every 4 hours.

There is anecdotal evidence that the CS92 uses this information to send DHW packets more frequently when the DHW temperature is near it's setpoint.

### Other Verbs

Less commonly, the controller will spontaneously broadcast this information:
```
049  I --- 01:145038 --:------ 01:145038 10A0 006 0013EC0003E8
```

Perhaps when it has not received an `RQ` for a period of time?

### Payload Structure

| segment | size  | contents  | ??? |
| ------------------- | ------- | ----------------------------------- | --- |
| unused | \[0:2\] | always 00 |  |
| setpoint | \[2:6\] | setpoint (degrees C) * 100  | 30.0 - 85.0 |
| overrun | \[6:8\] | minutes * 100  | 0 - 10 |
| differential | \[8:12\] | setpoint (degrees C) * 100  | 1.0 - 10.0 |

Where:
* setpoint is the target temperature in degrees Celsius
* overrun is a duration in minutes
* differential is 

### Sample Code
Using Python, the payload can be decoded as:
```python
def parser_10a0(payload) -> dict:
    def _cent(seqx) -> Optional[float]:
        return int(seqx, 16) / 100 if seqx != "7FFF" else None

    assert len(payload) / 2 == 6
    assert payload[:2] == "00"

    return {
        "setpoint": _cent(payload[2:6]),
        "overrun": _cent(payload[6:8]),
        "differential": _cent(payload[8:12]),
    }
```

### Related Packets
* [`0x1260`](https://github.com/Evsdd/The-Evohome-Project/wiki/0x1260:-DHW-temperature): DHW Temperature
* [`0x12A0`](https://github.com/Evsdd/The-Evohome-Project/wiki/0x10A0:-DHW-setpoint): DHW Setpoint
* [`0x1F41`](https://github.com/Evsdd/The-Evohome-Project/wiki/0x1F41:-DHW-mode): DHW Mode