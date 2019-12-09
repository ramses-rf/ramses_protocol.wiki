<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return actuator device(s) information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 000C 002 0300</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000C 006 000000139B34</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000C 012 03000011E3C5030000115B43</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                    |
| ------------------- | --------- | ------------------ |
| Zone                | \[0:2\]   | Zone number (0-11) |
| Device ID           | \[2:8\]   | Actuator device ID |
| Zone                | \[8:10\]  | Zone number (0-11) |
| Device ID           | \[10:16\] | Actuator device ID |
