The `0008` packet is an _instruction_ from the controller to an actuator that can relay a 'call for heat' to a device which can provide that heat (e.g. a boiler, or an electric radiator).  

Compare this with a `3150` packet, which is a _request_ for heat sent to the controller from a sensor (e.g. TRVs, thermostats). The controller could ignore or moderate this request (e.g. evohome's 'Optimum Stop' feature).

Most commonly, the actuator would be a BDR91 connected to boiler. Rarer configurations would include a zone with a BDR91, which is used to control a 3rd-party UFH system.

### Payload Structure

| segment   | size    | contents                               |
| --------- | ------- | -------------------------------------- |
| domain_id | \[0:2\] | 0xF9, 0xFA or 0zFC, or `zone_idx`      |
| demand    | \[2:4\] | (0x00 - 0xC8)                      |

These packets are always 2 bytes long.

In the majority of cases, the `domain_id` is one of:
 - `F9`: DHW
 - `FA`: CH
 - `FC`: the boiler

However, the domain_id could be a `zone_idx` (0x00-0x0B), representing an **Electric Heat** or **Zone Valve** zone.


| --- | --- | ---