| **Description:** | Actuator information.                             |
| ---------------- | ------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3EF0 003 00C8FF*** |
| **Examples:**    | ***RQ --- *CTL* *OTG* --:------ 3EF0 001 00*** |
| **Examples:**    | ***RP --- *OTB* *CTL* --:------ 3EF0 006 0000100000FF***  |
| **Examples:**    | ***RP --- *OTB* *CTL* --:------ 3EF0 006 0011100A00FF***  |
| **Examples:**    | ***RP --- *OTB* *CTL* --:------ 3EF0 006 004E100A00FF***  |


| **I Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Status              | \[2:4\] | 0x00 for off or 0xC8 for on i.e.100% |
| Unknown             | \[4:6\] | Fixed value 0xFF      |

| **RQ Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |

| **RP Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Unknown Flag                | \[2:4\] | Various values seen 0x11 to 0x4E      |
| Unknown             | \[4:6\] | Fixed value 0x10      |
| Status              | \[6:8\] | 0x00 for off or 0x0A for on i.e.100%       |
| Unknown             | \[8:10\] | Fixed value 0x00      |
| Unknown             | \[10:12\] | Fixed value 0xFF      |

