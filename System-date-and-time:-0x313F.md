<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the system date and time.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>TRV CTL</em> --:------ 313F 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 313F 009 00FC820064090607E0</strong></p>
<p><strong>W --- <em>GWY CTL</em> --:------ 313F 009 00600037120D0407E1</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                  |
| ------------------- | --------- | ------------------------------------------------ |
| Value               | \[2:4\]   | FC (write to device) or 60 (write to controller) |
| Time (seconds)      | \[4:6\]   |                                                  |
| Time (minutes)      | \[6:8\]   |                                                  |
| Time (hours)        | \[8:10\]  |                                                  |
| Date (day)          | \[10:12\] |                                                  |
| Date (month)        | \[12:14\] |                                                  |
| Date (year)         | \[14:18\] |                                                  |
