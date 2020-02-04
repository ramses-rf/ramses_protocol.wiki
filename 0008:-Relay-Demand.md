The `0008` packet is a 'call for heat' _instruction_ from the controller to a device which can provide that heat (e.g. a boiler, or an electric radiator); the call may go via a relay such as a BDR91.

Compare this with a `3150` packet, which is a _request_ for heat sent to the controller from a sensor (e.g. TRVs, thermostats). 

Usually the actuator is a BDR91 relay connected to boiler, but less common configurations would include a zone with a BDR91, which is used to control (say) a 3rd-party UFH system.

### Payload Structure

These packets are always 2 bytes long and contain a % demand, with a precision of 0.5%.

| segment   | size    | contents                               |
| --------- | ------- | -------------------------------------- |
| domain_id | \[0:2\] | 0xF9, 0xFA or 0xFC, or `zone_idx`      |
| demand    | \[2:4\] | %demand (0x00-0xC8)                      |

In the majority of cases, the `domain_id` is one of:
 - `F9`: stored DHW
 - `FA`: central heating (circulating volume)
 - `FC`: the boiler itself

However, the domain_id could also be a `zone_idx` (0x00-0x0B), representing an **Electric Heat** or **Zone Valve** zone.

The demand is either a percentage (0 to 100), or a boolean (0x00 = on, 0xC8 = off). If a relay/actuator cannot handle partial demands, then any non-zero value is 'on'.