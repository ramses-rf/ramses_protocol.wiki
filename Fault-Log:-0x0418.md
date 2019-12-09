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
<td><strong>RQ --- <em>HGI CTL</em> --:------ 0418 003 000000<br />
RP --- <em>CTL HGI</em> --:------ 0418 022 000000B0040201000000C29393117FFFFF7000139B30</strong></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                         |
| ------------------- | --------- | ----------------------- |
| Unknown             | \[0:2\]   | 00 Unknown              |
| Entry Type          | \[2:4\]   | (00=Fault,0x40=Restore) |
| Entry Number        | \[4:6\]   | Fault log entry number  |
| Todo                | \[6:10\]  |                         |
| Zone/Device         | \[10:12\] | (0-0xA, 0xFC etc)       |
| Device Type         | \[12:14\] | (1=Actuator,4=Sensor)   |
| Unknown             | \[14:18\] |                         |
| Date Time           | \[18:30\] |                         |
| Unknown             | \[30:38\] | fixed value 0xFFFF7000  |
| Device ID           | \[38:44\] |                         |
