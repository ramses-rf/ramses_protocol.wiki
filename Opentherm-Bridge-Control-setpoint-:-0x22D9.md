<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return information from the OT bridge sent by controller every 5min. Payload of response is the Control Setpoint temperature. This message is then followed by the 0x3220 message exchange.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>RQ --- <em>CTL OTB</em> --:------ 22D9 001 00</strong></p>
<p><strong>RP --- <em>OTB CTL</em> --:------ 22D9 003 0013EC</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Value on RP         | \[2:6\]  | Control setpoint temperature (degrees C) / 100     |


