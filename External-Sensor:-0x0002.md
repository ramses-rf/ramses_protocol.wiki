## <span class="underline">External Sensor: 0x0002</span>

<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the temperature from an external sensor. This command appears to have other uses which are still to be fully documented.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0002 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0002 004 007FFF01</strong></p>
<p><strong>I --- <em>TRV</em> --:------ <em>TRV</em> 0002 004 007FFF01</strong></p>
<p><strong>I --- <em>HGI</em> --:------ <em>HGI</em> 0002 008 0000000202045601</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                     |
| ------------------- | -------- | ----------------------------------- |
| Unknown             | \[0:2\]  |                                     |
| Temperature         | \[2:6\]  | Value/256 = temperature (degrees C) |
| Unknown             | \[6:8\]  |                                     |
| Unknown             | \[8:12\] |                                     |
