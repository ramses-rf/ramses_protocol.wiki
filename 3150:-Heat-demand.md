| **Description:** | Heat demand information from zone or device.    |
| ---------------- | ----------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *CTL* 3150 002 0A00*** |

| **Payload decode:** |         |                                                                           |
| ------------------- | ------- | ------------------------------------------------------------------------- |
| Zone/Device         | \[0:2\] | Zone (0-11) or Device number ((0xF9=Heating, 0xFA=Hot water, 0xFC=Boiler) |
| Demand              | \[2:4\] | Heat demand (0-200)                                                       |
