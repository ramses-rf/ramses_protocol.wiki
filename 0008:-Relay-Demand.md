The `0008` packet is an _instruction_ from the controller to an actuator that can provide heat (e.g. a BDR91).  Compare this with a `3150`, which is a _request_ for heat from a sensor to the evohome controller.

These packets are always 2 bytes long.

| --- | --- | ---