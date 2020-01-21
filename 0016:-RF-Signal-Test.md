<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the signal strength between devices.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0016 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 0016 002 0019</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 0016 002 0000</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 0016 002 0024</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                  |
| ------------------- | ------- | ---------------- |
| Unknown             | \[0:2\] | Fixed value 0x00 |
| Signal strength     | \[2:4\] |                  |
