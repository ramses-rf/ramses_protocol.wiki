A BDR91A relay is hard-wired and thus always listening for packets.

A BDR91A can be used as:
 - a boiler relay
 - a DHW valve (as used with a CS92)
 - a relay for an **Electric Zone** (doesn't call for heat)
 - a relay for a **Zone Valve** zone (as above, but calls for heat)

### Respondable Packets

A BDR91A will respond to a `RQ` sent to `0008`, `0016`, `1100`, `1FC9`, and `3EF1`:
```text
15:14:48.269 095 RQ --- 18:013393 13:237335 --:------ 0008 001 00
15:14:51.278 060 RP --- 13:237335 18:013393 --:------ 0008 002 000A

15:18:18.679 095 RQ --- 18:013393 13:237335 --:------ 0016 001 00
15:18:21.687 059 RP --- 13:237335 18:013393 --:------ 0016 002 0012

20:45:55.105 095 RQ --- 18:013393 13:237335 --:------ 1100 001 00
20:45:55.106 055 RP --- 13:237335 18:013393 --:------ 1100 008 000C1400007FFF01

11:41:42.708 095 RQ --- 18:013393 13:237335 --:------ 3EF1 001 00
11:41:42.709 055 RP --- 13:237335 18:013393 --:------ 3EF1 007 00017F005300FF
```

Specifically, BDR91A configured as a boiler relay will respond to a `1FC9` thus (dashes/spaces added to the payload for readability):
```
01:45:10.238 095 RQ --- 18:013393 13:237335 --:------ 1FC9 001 00
01:45:10.239 053 RP --- 13:237335 18:013393 --:------ 1FC9 012 00-3EF0-379F17 00-3B00-379F17
```

Whilst a BDR91A configured as a DHW valve will respond:
```
21:34:30.720 053 RP --- 13:106039 18:013393 --:------ 1FC9 006 00-3EF0-359E37
```

The boiler relay includes `3B00`, whilst the DHW relay does not.

Note that the `RQ`s payload is ignored, and all `RP`s have a `domain_id` of `00`. Only commands up to `4000` have been tested.