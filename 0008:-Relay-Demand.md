The `0008` packet is an _instruction_ from the controller to an actuator (e.g. a BDR91) that can relay that call fro heat to a device (e.g. boiler, infrared panel UFH) that can provide heat.  

Compare this with a `3150`, which is a _request_ for heat from a sensor (e.g. a HR92) to the evohome controller.

### Payload Structure

| segment   | size    | contents                               |
| --------- | ------- | -------------------------------------- |
| domain_id | \[0:2\] | 0xF9, 0xFA or 0zFC, or `zone_idx`      |
| demand    | \[2:4\] | (0x00 - 0xC8)                      |

These packets are always 2 bytes long.

| --- | --- | ---