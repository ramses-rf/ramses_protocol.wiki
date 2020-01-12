<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the hot water temperature.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>HGI CTL</em> --:------ 1260 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 1260 003 00170E</strong></p>
<p><strong>RP --- <em>DHW</em> --:------ <em>DHW</em> 1260 003 00170E</strong></p>
</td>
</tr>
</tbody>
</table>

| **Payload decode:** |         |                                     |
| ------------------- | ------- | ----------------------------------- |
| DHW Zone            | \[0:2\] | Value = 00                          |
| Temperature         | \[2:6\] | Value/100 = temperature (degrees C) |
