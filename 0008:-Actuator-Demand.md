The `0008` packet is an _instruction_ from the controller to an actuator that can relay a 'call for heat' to a device which can provide that heat (e.g. a boiler, or an electric radiator).  

Compare this with a `3150` packet, which is a _request_ for heat sent to the controller from a sensor (e.g. TRVs, thermostats). 

Usually the actuator is a BDR91 connected to boiler, but less common configurations would include a zone with a BDR91, which is used to control (say) a 3rd-party UFH system.

### Payload Structure

These packets are always 2 bytes long and contain a % demand, with a precision of 0.5%.

| segment   | size    | contents                               |
| --------- | ------- | -------------------------------------- |
| domain_id | \[0:2\] | 0xF9, 0xFA or 0xFC, or `zone_idx`      |
| demand    | \[2:4\] | (0x00-0xC8)                      |

In the majority of cases, the `domain_id` is one of:
 - `F9`: DHW
 - `FA`: CH
 - `FC`: the boiler

However, the domain_id could be a `zone_idx` (0x00-0x0B), representing an **Electric Heat** or **Zone Valve** zone.


| --- | --- | ---