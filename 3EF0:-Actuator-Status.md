| **Description:** | Actuator information.                             |
| ---------------- | ------------------------------------------------- |
| **Examples:**    | ***I --- *TRV* --:------ *TRV* 3EF0 003 00C8FF*** |
| **Examples:**    | ***RQ --- *CTL* *OTB* --:------ 3EF0 001 00*** |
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
| Boiler Modulation Level        | \[2:4\] | Boiler Modulation percentage in %  |
| Unknown             | \[4:6\] | Fixed value 0x10      |
| Flame Status        | \[6:8\] | Boiler Flame status 0x0A for On, other values seen like 0x00, 0x02, 0x0C for Off  |
| Unknown             | \[8:10\] | Fixed value 0x00      |
| Unknown             | \[10:12\] | Fixed value 0xFF      |

The 3EF0 packets I see - for BDR91s - are length 3, always:
- 00, then
- 00 or C8 (which is usually a % (after /2), but I only ever saw 0% & 100%), then
- FF
From the Wiki, I see 3EF0 for OTB are length 6:
- 00, then one of 00, 11, 4E (which is probably a %, from 00 to C8), then
- 10 (always?), then
- 00 I0A, then
- 00FF.