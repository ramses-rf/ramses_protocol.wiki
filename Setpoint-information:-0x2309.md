<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the zone setpoint.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 2309 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 2309 003 000729</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 2309 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 2309 003 000729</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |      |                                                          |
| ------------------- | ---- | -------------------------------------------------------- |
| Zone                |[0:2] | Zone number(0-11)                                        |
| Setpoint            |[2:6] | Setpoint temperature value/256 = temperature (degrees C) |
