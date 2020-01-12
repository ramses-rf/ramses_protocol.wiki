A DHW sensor (CS92 Wireless Cylinder Thermostat) will spontaneously broadcast `1260` packets with the latest temperature of stored hot water:
```
053  I --- 07:045960 --:------ 07:045960 1260 003 000EA5
```

This will be the DHW temperature displayed in the Evohome controller's UI.

It is unclear when these packets are sent (it is certainly not periodic), but there is anecdotal evidence that they are sent more frequently when the device is near it's setpoint.

### Other Verbs

The controller (not the sensor) will always respond to an `RQ` with what it believes to be the latest temperature:
```
095 RQ --- 18:013393 01:145038 --:------ 1260 001 00
045 RP --- 01:145038 18:013393 --:------ 1260 003 000F1D
```

The `RQ` payload must be `00`.

### Payload Structure

| segment | size  | contents  |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | current temperature (degrees C) / 100       |

The DHW temperature is multiplied by 100 and stored as a hexadecimal value. If the segment is `7FFF`, then the temperature is unknown.

### Sample Code
Using Python, the payload can be decoded as:
```python
dhw_temperature = int(payload[2:], 16) / 100 if payload[2:] != "7FFF" else None
```


<table>
<thead>
<tr class="header">
<th><strong>Payload decode:</strong></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Unknown</td>
<td>[0:2]</td>
<td></td>
</tr>
<tr class="even">
<td>Setpoint</td>
<td>[2:6]</td>
<td>Setpoint temperature value/256 = temperature (degrees C)</td>
</tr>
<tr class="odd">
<td>Overrun</td>
<td>[6:8]</td>
<td>Unknown</td>
</tr>
<tr class="even">
<td>Differential</td>
<td>[8:12]</td>
<td>Differential temperature value/256 = temperature (degrees C)<br />
(read-only)</td>
</tr>
</tbody>
</table>
