| **Description:** | Actuator information.                             |
| ---------------- | ------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3EF0 003 00C8FF*** |
| **Examples:**    | ***RQ --- *CTL* *OTG* --:------ 3EF0 001 00*** |
| **Examples:**    | ***RP --- *OTG* *CTL* --:------ 3EF0 006 0000100000FF***  |


| **I Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Status              | \[2:4\] | Device status (0-200) |
| Unknown             | \[4:6\] | Fixed value 0xFF      |

| **RQ Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |

| **RP Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Unknown             | \[2:4\] | Fixed value 0x00      |
| Unknown             | \[4:6\] | Fixed value 0x10      |
| Unknown             | \[6:8\] | Fixed value 0x00      |
| Unknown             | \[8:10\] | Fixed value 0x00      |
| Unknown             | \[10:12\] | Fixed value 0xFF      |

