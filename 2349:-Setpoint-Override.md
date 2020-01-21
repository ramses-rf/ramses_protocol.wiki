<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Set a temporary, permanent or timed override of a zone's setpoint.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>W --- <em>GWY CTL</em> --:------ 2349 007 0001F400FFFFFF</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 2349 013 0001F400FFFFFF0064090607E0</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                             |
| ------------------- | --------- | --------------------------------------------------------------------------- |
| Zone                | \[0:2\]   | Zone number (0-11)                                                          |
| Setpoint            | \[2:6\]   | Setpoint temperature (0500-FFFF)                                            |
| Type                | \[6:8\]   | Override Type (0=None (follow schedule), 1=Temporary, 2=Permanent, 4=Timed) |
| Unknown             | \[8:14\]  | Unknown                                                                     |
| Time (minutes)      | \[14:16\] |                                                                             |
| Time (hours)        | \[16:18\] |                                                                             |
| Date (day)          | \[18:20\] |                                                                             |
| Date (month)        | \[20:22\] |                                                                             |
| Date (year)         | \[22:26\] |                                                                             |
