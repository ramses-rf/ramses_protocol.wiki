<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return zone configuration information.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td>
<p><strong>RQ --- <em>HGI CTL</em> --:------ 000A 001 00</strong></p>
<p><strong>RP --- <em>CTL HGI</em> --:------ 000A 006 001001F40DAC</strong></p>
<p><strong>W --- 22:060293 01:078710 --:------ 000A 006 020001F40DAC</strong></p>
<p><strong>I --- 01:078710 22:060293 --:------ 000A 006 021001F40DAC</strong></p>
</td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                                         |
| ------------------- | -------- | ------------------------------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)                                      |
| Zone Flags          | \[2:4\]  | To do (add bit flag decode)                             |
| Min                 | \[4:8\]  | Minimum temperature (value/100 = temperature degrees C) |
| Max                 | \[8:12\] | Maximum temperature (value/100 = temperature degrees C) |

### Related Packets
* [`0x000A`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/0x000A:-Zone-Configuration): Zone Configuration
* [`0x1F09`](https://github.com/Evsdd/The-Evohome-Project/wiki/0x1F09:-Device-Sync): System Sync
* [`0x2309`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/0x2309:-Zone-Setpoint): Zone Setpoint
* [`0x30C9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/0x30C9:-Zone-Temperature): Zone Temperature
