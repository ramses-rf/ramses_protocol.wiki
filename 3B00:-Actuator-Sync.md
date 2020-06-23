# Actuator Sync

The `3B00` packet appears to synchronize a heating cycle between the heat source and the actuators (i.e. those devices requesting heat). The cycle is initiated by the controller announcing a `3B00` at a regular rate, with a frequency which appears related to the TPI cycle rate (see packet `1100`).

There are two distinct scenarios for the heat-source controller (aka boiler relay, TPI relay):
1. a BDR relay (`13:`), controlling an on/off (TPI) heat source (e.g. a gas boiler, or a community HW scheme)
2. a OTB bridge (`10:`), controlling a modulated heat source (i.e. an OpenTherm boiler)

There is a clear relationship between a `3B00` and `3EF0` packets. 

### Example - TPI relay
Scenario 1: a series of two `3B00` cycles where the heat source controller is an on/off relay (BDR91):
```
16:53:37.586 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
16:53:38.506 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
16:53:38.598 045  I --- 13:081807 --:------ 13:081807 3EF0 003 0000FF
16:53:40.506 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
17:03:33.389 055  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
17:03:33.590 055  I --- 13:237335 --:------ 13:237335 3EF0 003 0000FF
```
```
17:03:37.978 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
17:03:38.369 045  I --- 13:081807 --:------ 13:081807 3EF0 003 0000FF
17:03:38.394 045  I --- 13:163733 --:------ 13:163733 3EF0 003 0000FF
17:03:38.518 045  I --- 13:106039 --:------ 13:106039 3EF0 003 0000FF
17:13:33.500 045  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
17:13:33.602 045  I --- 13:237335 --:------ 13:237335 3EF0 003 0000FF
```
The cycle is initiated by an announcement from the controller (note the `FC` at the start of the payload), and is repeated every 10 minutes.
```
17:03:37.978 045  I --- 01:145038 --:------ 01:145038 3B00 002 FCC8
```
Here, there are several electrical actuators (BDR relays, e.g. Zone Valve zone), but the boiler is controlled by `13:237335`, as identified by its `3B00` packet at the end of the cycle.
```
17:13:33.500 045  I --- 13:237335 --:------ 13:237335 3B00 002 00C8
```
> Tip: a TPI relay (if any) can be reliably identified as the `13:` device which periodically sends a `3B00` packet.

### Example - OpenTherm Bridge
Scenario 2: a series of two 3B00 cycles where the heat source controller is a OpenTherm bridge (OTB, R8810):
```
11:00:31.387291 045  I --- 01:078710 --:------ 01:078710 3B00 002 FCC8
11:00:31.490990 045  I --- 13:109598 --:------ 13:109598 3EF0 003 0000FF
11:00:32.317686 045  I --- 13:114333 --:------ 13:114333 3EF0 003 0000FF
11:00:49.378946 045 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
11:00:49.606205 045 RP --- 10:067219 01:078710 --:------ 3EF0 006 0000100A00FF
11:01:49.744818 045 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
11:01:59.920265 045 RP --- 10:067219 01:078710 --:------ 3EF0 006 0011100A00FF
11:02:49.912420 045 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
  ...
11:20:31.498919 045  I --- 13:109598 --:------ 13:109598 3EF0 003 0000FF
11:20:32.326939 045  I --- 13:114333 --:------ 13:114333 3EF0 003 0000FF
```
```
11:20:34.460499 047  I --- 01:078710 --:------ 01:078710 3B00 002 FCC8
11:20:35.072355 045  I --- 13:109598 --:------ 13:109598 3EF0 003 0000FF
11:20:35.313503 045  I --- 13:114333 --:------ 13:114333 3EF0 003 0000FF
11:20:55.958504 047 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
11:20:57.573442 045 RP --- 10:067219 01:078710 --:------ 3EF0 006 0000100000FF
11:21:56.030533 050 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
11:22:06.070452 045 RP --- 10:067219 01:078710 --:------ 3EF0 006 0000100000FF
11:22:56.112211 047 RQ --- 01:078710 10:067219 --:------ 3EF0 001 00
  ...
11:40:34.507368 045  I --- 13:109598 --:------ 13:109598 3EF0 003 0000FF
11:40:35.324785 045  I --- 13:114333 --:------ 13:114333 3EF0 003 0000FF
```
In this instance, the cycle rate is every 20 minutes.

Unlike the BDR, the OTB does not send a `3B00` at the end of the cycle.  Instead, but there is a sequence of `RP`/`RQ` packets every minute until the end of the cycle.

### Payload decode
| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| domain_id           | \[0:2\] | `0xF9`=Heating, `0xFA`=DHW, `0xFC`=Boiler |
| state               | \[2:4\] | State (`00`-`C8`)                         |

Packets from BDRs will have a `domain_id` of `00`.

Values of `C8` are usually a percentage, but in the case of `3B00` seems of be only `00` or `C8` (off/on).