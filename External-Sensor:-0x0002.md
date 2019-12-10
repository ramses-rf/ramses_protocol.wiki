| Description: |Request or return the temperature from an external sensor. This command appears to have other uses which are still to be fully documented
|:-----|:----|
| <strong>Examples: | RQ --- <em>HGI CTL</em> --:------ 0002 001 00
| | RP --- <em>CTL HGI</em> --:------ 0002 004 007FFF01
| | I --- <em>TRV</em> --:------ <em>TRV</em> 0002 004 007FFF01
| | I --- <em>HGI</em> --:------ <em>HGI</em> 0002 008 0000000202045601


| **Payload decode:** |          |                                     |
| ------------------- | -------- | ----------------------------------- |
| Unknown             | \[0:2\]  |                                     |
| Temperature         | \[2:6\]  | Value/256 = temperature (degrees C) |
| Unknown             | \[6:8\]  |                                     |
| Unknown             | \[8:12\] |                                     |
