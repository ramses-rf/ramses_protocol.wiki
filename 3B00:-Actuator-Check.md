# Actuator check message

### Examples
```
I --- BDR:123456 --:------ BDR:123456 3B00 002 00C8
I --- CTL:123456 --:------ CTL:123456 3B00 002 FCC8
```

| **Payload decode:** |         |                                           |
| ------------------- | ------- | ----------------------------------------- |
| domain_id           | \[0:2\] | `0xF9`=Heating, `0xFA`=DHW, `0xFC`=Boiler |
| state               | \[2:4\] | State (`00`-`C8`)                         |

Packets from BDRs will have a `domain_id` of `00`.

Values of `C8` are usually a percentage, but in the case of `3B00` seems of be only `00` or `C8` (off/on).