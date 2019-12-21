# Actuator check message
BDRs and OTBs will respond to an RQ with a payload of `0000`:

### Examples
```
--- RQ --- HGI:002563 BDR:114333  --:------ 3EF1 002 0000
--- RP --- BDR:114333 HGI:002563  --:------ 3EF1 007 0000DC00DC00FF
```

It seems OTBs have a different payload: `007FFF003C1710`

|           | **Name**            |  **Notes**                                |
| --------- | ------------------- | ----------------------------------------- |
| `[0:2]`   | domain_id           | always `00`                               |
| `[2:6]`   | unknown_0           | from `0001` to `02FF` ??                  | 
| `[6:10]`  | unknown_1           | same or lower than unknown_0              |
| `[10:12]` | state               | `00`-`C8`, likely a %                     |
| `[12:14]` | unknown_2           | always `FF`                               |