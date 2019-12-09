<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or set the hot water setpoint (differential read-only).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>GWY CTL</em> --:------ 10A0 001 00</strong></p>
<p><strong>RP --- <em>CTL GWY</em> --:------ 10A0 006 0016A80003E8</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 10A0 006 0016A80003E8</strong></p></td>
</tr>
</tbody>
</table>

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
