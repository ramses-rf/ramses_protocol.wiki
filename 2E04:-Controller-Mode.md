<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the controller mode.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 2E04 001 FF</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 2E04 008 01FFFFFFFFFFFF00</strong></p>
<p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 2E04 008 01FFFFFFFFFFFF00</strong></p>
<p><strong>W --- <em>GWY</em> --:------ <em>CTL</em> 2E04 008 01FFFFFFFFFFFF00</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |           |                                                                          |
| ------------------- | --------- | ------------------------------------------------------------------------ |
| Mode                | \[0:2\]   | Program mode (0=Auto, 1=Heating Off, 2=Eco, 3=Away, 4=Day off, 7=Custom) |
| Time (minutes)      | \[2:4\]   |                                                                          |
| Time (hours)        | \[4:6\]   |                                                                          |
| Date (day)          | \[6:8\]   |                                                                          |
| Date (month)        | \[8:10\]  |                                                                          |
| Date (year)         | \[10:12\] |                                                                          |
| Type                | \[12:14\] | Program type (0=Permanent, 1=Timed)                                      |
