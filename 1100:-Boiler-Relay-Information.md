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

| **Payload decode:** |           |                                      |
| ------------------- | --------- | ------------------------------------ |
| Device              | \[0:2\]   | 0x00 or 0xFC=Boiler                  |
| Cycle Rate          | \[2:4\]   | Cycles (/hour): value / 4            |
| Min                 | \[4:6\]   | Minimum on time (minutes): value / 4 |
| Unknown             | \[6:10\]  |                                      |
| Unknown             | \[10:16\] |                                      |
