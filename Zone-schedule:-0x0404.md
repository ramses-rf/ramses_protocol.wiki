<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the weekly zone setpoint schedule.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 0404 007 007 00200008000100</strong></p>
<p><strong>RP --- <em>HGI CTL</em> --:------ 0404 048 0020000829010368816DCCC10D8030084051A0881DA8078F3D398303388B733A8A9A686CDACF8D1F7822FF1C2A5272C9</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                                                                           |
| ------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------- |
| Zone                | \[0:2\]   | Zone number (0-11)                                                                                                        |
| Message Number      | \[10:12\] | (1-n)                                                                                                                     |
| Message Total       | \[12:14\] | (0=first request, n=Total messages)                                                                                       |
| Schedule            | \[14:55\] | Zlib compressed weekly setpoints (variable package length, max = 41). To do (add info on uncompressed setpoint structure) |
