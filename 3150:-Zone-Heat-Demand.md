The `3150` packet is a _request_ for heat, sent to the controller from a sensor (e.g. TRVs, thermostats). 

Compare this with a `0008` packet is an _instruction_ from the controller to an actuator that can relay a 'call for heat' to a device which can provide that heat (e.g. a boiler, or an electric radiator).  

The controller could ignore or moderate this request (e.g. evohome's 'Optimum Stop' feature).


| **Description:** | Heat demand information from zone or device.    |
| ---------------- | ----------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *CTL* 3150 002 0A00*** |

| **Payload decode:** |         |                                                                           |
| ------------------- | ------- | ------------------------------------------------------------------------- |
| Zone/Device         | \[0:2\] | Zone (0-11) or Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Demand              | \[2:4\] | Heat demand (0-200)                                                       |
