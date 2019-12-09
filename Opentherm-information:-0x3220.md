<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return opentherm values from the boiler via an opentherm bridge.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000050000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C00500FF</strong></p>
<p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000110000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C0110000</strong></p>
<p><strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000120000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0040120100<br />
RQ --- <em>CTL OFG</em> --:------ 3220 005 0080130000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0070130000<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 0080190000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C0194280<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 00801A0000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00701A0000<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 00801C0000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 00C01C3C80<br />
RQ --- <em>CTL HGI</em> --:------ 3220 005 0080730000<br />
RP --- <em>OFG CTL</em> --:------ 3220 005 0070730000</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Flag                | \[2:4\]  | Unknown)                              |
| Parameter           | \[4:6\]  | Opentherm parameter                   |
| Value               | \[6:10\] | Value (for temperature divide by 256) |

