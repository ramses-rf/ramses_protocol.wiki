`1030` is for the configuration of a zone of type: **Mixing Zone Vale** (these use a HM80):
```
095  I --- --:------ --:------ 12:259810 1030 016 01C80137C9010FCA0196CB010FCC0101
074  I --- 01:145038 --:------ 01:145038 1030 016 0AC80137C9010FCA0196CB010FCC0101
```
Note the payload starts with a `zone_idx` `(00`-`0B`), and:
```
0A C8-0137 C9-010F CA-0196 CB-010F CC-0101
```
That is, there is an array of 5 parameters where, after ignoring the first byte (which is always `0x01`):
 - `C8` is **Max Flow Temp** (0-99 C, default 55 is `0x37`)
 - `C9` is **Pump Run Time** (0-50 mins, default 15 is `0x0F`)
 - `CA` is **Actuator Run Time** (10-240 secs, default 150 is `0x96`)
 - `CB` is **Min Flow Temp** (0-99 C, default 15 is `0x0F`)
 - `CC` is unknown (appears to be always `0x01`)