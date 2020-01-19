<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Unknown</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 1290 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 1290 003 003E22</strong></p></td>
</tr>
</tbody>
</table>

### Payload Structure

| segment | size  | contents  |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | current temperature (degrees C) * 100       |

Note that the temperature could be less than zero, and will be a two's complement number. If the segment is `7FFF`, then the temperature is unknown.
