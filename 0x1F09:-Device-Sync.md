All devices are synchronized with the Evohome controller in a periodic cycle of of about 2-3 minutes in duration. This duration varies between systems but, by necessity, is always the same for a given instance of Evohome.

An Evohome controller sends three unsolicited packets at the start of every cycle:  
```
06:00:37.246 045  I --- CTL:145038  --:------ CTL:145038 1F09 003 FF073F
06:00:37.248 045  I --- CTL:145038  --:------ CTL:145038 2309 021 0005DC010...
06:00:37.250 045  I --- CTL:145038  --:------ CTL:145038 30C9 021 000776010...
```
Where `2309` is the setpoints, and `3C09` the temperatures, of the zones known to the controller.

Battery powered devices, which do not normally have their radios powered on, know to wake up an listen at the start of every cycle for new setpoints, temperatures, etc.

If a device has not heard from the controller for a while (e.g. replacing dead batteries), it will not know when the next cycle will start, so will send an `RQ` for this information.  The controller will respond with the time until the start of the next cycle:
```
15:17:44.602 078 RQ --- TRV:189076 CTL:145038  --:------ 1F09 001 00
15:17:44.663 045 RP --- CTL:145038 TRV:189076  --:------ 1F09 003 000280
```


|Description: | Request or return the device synchronisation time information which controls device sleep cycle |
|:------------------- |:----- |
|Examples: | I --- <em>CTL</em> --:------ <em>CTL</em> 1F09 003 FF0843
| | RQ --- <em>TRV CTL</em> --:------ 1F09 001 00
| | RP --- <em>CTL TRV</em> --:------ 1F09 003 000294


| **Payload decode:** | To do |  |
| ------------------- | ----- | ---- |

When a device hasn't heard from the controller for a while due to signal
problems it sends a regular 1F09 RQ to the controller every few minutes
and when the controller successfully receives one of these RQs it sends
an RP with a payload indicating how long until the next scheduled 1F09.
This can be interpreted as telling the device that it can go to sleep for this
period of time and then wake to receive the normal scheduled 1F09.
 
***RQ --- *TRV CTL* --:------ 1F09 001 00***  
***RP --- *CTL TRV* --:------ 1F09 003 00045B***