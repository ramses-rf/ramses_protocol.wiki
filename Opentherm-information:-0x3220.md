| Description: | Request or return opentherm values from the boiler via an opentherm bridge |
|:--|:--|
|<strong>Examples:|<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000050000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C00500FF
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000110000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C0110000
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0000120000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0040120100
| |<strong>RQ --- <em>CTL OFG</em> --:------ 3220 005 0080130000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0070130000
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 0080190000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C0194280
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 00801A0000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00701A0000
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 00801C0000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 00C01C3C80
| |<strong>RQ --- <em>CTL HGI</em> --:------ 3220 005 0080730000
| |<strong>RP --- <em>OFG CTL</em> --:------ 3220 005 0070730000


| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Flag                | \[2:4\]  | Unknown)                              |
| Parameter           | \[4:6\]  | Opentherm parameter                   |
| Value               | \[6:10\] | Value (for temperature divide by 256) |

