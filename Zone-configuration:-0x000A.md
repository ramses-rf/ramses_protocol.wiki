<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return zone configuration information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 000A 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000A 006 001001F40DAC</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                                         |
| ------------------- | -------- | ------------------------------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)                                      |
| Zone Flags          | \[2:4\]  | To do (add bit flag decode)                             |
| Min                 | \[4:8\]  | Minimum temperature (value/256 = temperature degrees C) |
| Max                 | \[8:12\] | Maximum temperature (value/256 = temperature degrees C) |
