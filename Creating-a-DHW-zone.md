First, the CS92A is bound as a sensor (the controller is listening):
```
16:32:10.928 055  I --- 07:045960 --:------ 07:045960 1FC9 012 00-1260-1CB388 00-1FC9-1CB388
16:32:10.942 045  W --- 01:145038 07:045960 --:------ 1FC9 006 00-10A0-06368E
16:32:10.967 054  I --- 07:045960 01:145038 --:------ 1FC9 006 00-1260-1CB388
```
For the `1FC9` (bind) payloads, each entry is <zone_idx> <pkt_code> <device_id>:
 - the CS92A is offering `1260` (DHW temperature) and `1FC9` 
 - then `10A0` (DHW parameters)
 - then `1260` (DHW temperature)

Then:
```
16:35:55.418 045  I --- 01:145038 --:------ 01:145038 0005 004 000D0100
```

Finally, an actuator to the same zone (the BDR91A is in listen mode, the controller sends the first signal):
```
16:33:26.749 051  I --- 01:145038 --:------ 01:145038 1FC9 018 FA-0008-06368E FC-3B00-06368E FA-1FC9-06368E
16:33:28.010 052  W --- 13:106039 01:145038 --:------ 1FC9 006 00-3EF0-359E37
16:33:28.025 049  I --- 01:145038 13:106039 --:------ 1FC9 006 00-FFFF-06368E
```
For the `1FC9` (bind) payloads:
 - the controller is offering `0008`, `3B00` (for `FC`, not for a zone) and `1FC9`
 - the actuator binding is for `3EF0`
 - the purpose of the 3rd packet is unclear 

