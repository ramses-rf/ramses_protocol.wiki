<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the zone name.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0004 002 0000</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0004 022 0000436C6F616B726F6F6D0000000000000000000000</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                 |
| ------------------- | -------- | ------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)              |
| Zone name           | \[2:44\] | Zone name (21 ASCII characters) |