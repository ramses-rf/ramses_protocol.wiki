<th>Actuator check message.</th>
### Examples
```
I --- BDR --:------ BDR 3B00 002 00C8
I --- CTL --:------ CTL 3B00 002 FCC8
```

| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| device_id           | \[0:2\] | `0xF9`=Heating, `0xFA`=DHW, `0xFC`=Boiler |
| demand              | \[2:4\] | Demand (`00`-`C8`)                     |
