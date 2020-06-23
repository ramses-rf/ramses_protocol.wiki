# Actuator Sync

There is a clear relationship between a `3B00` and `3EF0` packets. The cycle appears related to the TPI cycle rate (see packet `1100`), and is initiated by the TPI relay (either a `13:` or a `10:`) sending a `3B00`.
 - the controller responds with a corresponding `3B00`.
 - all relays (including the TPI relay) will respond with a `3EF0` 

### Examples
Here is series of three `3B00` cycles.

```
17:33:33.324 045  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
17:33:33.625 045  I --- 13:237335 --:------ 13:237335 3EF0 003 0000FF
17:33:36.454 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
17:33:36.552 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
17:33:36.674 045  I --- 13:081807 --:------ 13:081807 3EF0 003 0000FF
17:33:36.721 045  I --- 13:163733 --:------ 13:163733 3EF0 003 0000FF
--
17:43:33.036 045  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
17:43:33.637 045  I --- 13:237335 --:------ 13:237335 3EF0 003 0000FF
17:43:35.746 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
17:43:36.445 045  I --- 13:081807 --:------ 13:081807 3EF0 003 0000FF
17:43:36.499 045  I --- 13:163733 --:------ 13:163733 3EF0 003 0000FF
17:43:36.564 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
--
17:53:33.147 045  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
17:53:33.648 045  I --- 13:237335 --:------ 13:237335 3EF0 003 0000FF
17:53:35.938 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
17:53:36.216 045  I --- 13:081807 --:------ 13:081807 3EF0 003 0000FF
17:53:36.278 045  I --- 13:163733 --:------ 13:163733 3EF0 003 0000FF
17:53:36.575 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
```

| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| domain_id           | \[0:2\] | `0xF9`=Heating, `0xFA`=DHW, `0xFC`=Boiler |
| state               | \[2:4\] | State (`00`-`C8`)                         |

Packets from BDRs will have a `domain_id` of `00`.

Values of `C8` are usually a percentage, but in the case of `3B00` seems of be only `00` or `C8` (off/on).