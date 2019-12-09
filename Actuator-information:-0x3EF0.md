| **Description:** | Actuator information.                             |
| ---------------- | ------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3EF0 003 00C8FF*** |

| **Payload decode:** |         |                       |
| ------------------- | ------- | --------------------- |
| Unknown             | \[0:2\] | Fixed value 0x00      |
| Status              | \[2:4\] | Device status (0-200) |
| Unknown             | \[4:6\] | Fixed value 0xFF      |

