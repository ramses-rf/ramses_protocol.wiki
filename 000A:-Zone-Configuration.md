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
<p><strong>W --- <em>THM CTL</em> --:------ 000A 006 020001F40DAC</strong></p>
<p><strong>I --- <em>CTL THM</em> --:------ 000A 006 021001F40DAC</strong></p>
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
* [`000A`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/000A:-Zone-Configuration): Zone Configuration
* [`1F09`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/1F09:-System-Synchronization): System Synchronization
* [`2309`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/2309:-Zone-Setpoint): Zone Setpoint
* [`30C9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/30C9:-Zone-Temperature): Zone Temperature
