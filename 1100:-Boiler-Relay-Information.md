<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Boiler/relay control information (related to relay/boiler status)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>TRV</em> --:------ <em>TRV</em> 1100 008 00180400007FFF01</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 1100 008 FC180400007FFF01</strong></p>
<p><strong>I --- <em>THM</em> --:------ <em>THM</em> 1100 008 000C0404FF009601</strong></p>
<p><strong>I --- --:------ --:------ <em>THM</em> 1100 005 0018040400</strong></p></td>
</tr>
</tbody>
</table>

### Payload Structure

| segment | size |    description   |
| ------------------- | --------- | ------------------------------------ |
| domain_id               | \[0:2\]   | 0xFC=Boiler, otherwise 0x00      |
| cycle_rate              | \[2:4\]   | Cycles/hour * 4            |
| minimum_on_time         | \[4:6\]   | minimum on time, minutes * 4  |
| minimum_off_time        | \[6:10\]  | minimum off time, minutes * 4  |
| proportional_band_width | \[10:14\] | degrees C * 100            |
| unknown                 | \[14:16\] | always 0x01 ?               |
