<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Actuator check message.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>BDR</em> --:------ <em>BDR</em> 3B00 002 00C8</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 3B00 002 FCC8</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| Device              | \[0:2\] | 0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler |
| Status              | \[2:4\] | Device Status (0-200)                     |
