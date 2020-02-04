The `0008` packet is an _instruction_ from the controller to an actuator (e.g. a BDR91) that can relay that instruction to a device (e.g. boiler, infrared panel UFH) that can provide heat.  

Compare this with a `3150`, which is a _request_ for heat from a sensor (e.g. a HR92) to the evohome controller.

These packets are always 2 bytes long.

| --- | --- | ---