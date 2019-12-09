<table>
<thead>
<tr class="header">
<th><strong>Description:</strong></th>
<th>Request or return the device synchronisation time information which controls device sleep cycle.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Examples:</strong></td>
<td><p><strong>I --- <em>CTL</em> --:------ <em>CTL</em> 1F09 003 FF0843</strong></p>
<p><strong>RQ --- <em>TRV CTL</em> --:------ 1F09 001 00</strong></p>
<p><strong>RP --- <em>CTL TRV</em> --:------ 1F09 003 000294</strong></p></td>
</tr>
</tbody>
</table>

| **Payload decode:** | To do |
| ------------------- | ----- |

When a device hasn't heard from the controller for a while due to signal
problems it sends a regular 1F09 RQ to the controller every few minutes
and when the controller successfully receives one of these RQs it sends
an RP with a payload indicating how long until the next scheduled 1F09.
I interpret this as telling the device that it can go to sleep for this
period of time and then wake to receive the normal scheduled 1F09.  
***RQ --- *TRV CTL* --:------ 1F09 001 00***  
***RP --- *CTL TRV* --:------ 1F09 003 00045B***