A BDR91A relay 

It is hard-wired and always listening for packets.

### Respondable Packets

All BDR91A will respond to a `000A`, `0016`, `1100`, `1FC9`.

If the BDR91A is a boiler relay, then it will also respond to a `3B00`.

Unknown `3EF0`.

```text
15:14:48.269 095 RQ --- 18:013393 13:237335 --:------ 0008 001 01
15:14:51.278 060 RP --- 13:237335 18:013393 --:------ 0008 002 000A

15:18:18.679 095 RQ --- 18:013393 13:237335 --:------ 0016 001 01
15:18:21.687 059 RP --- 13:237335 18:013393 --:------ 0016 002 0012

20:45:55.105 095 RQ --- 18:013393 13:237335 --:------ 1100 001 01
20:45:55.106 055 RP --- 13:237335 18:013393 --:------ 1100 008 000C1400007FFF01

01:45:10.238 095 RQ --- 18:013393 13:237335 --:------ 1FC9 001 01
01:45:10.239 053 RP --- 13:237335 18:013393 --:------ 1FC9 012 003EF0379F17003B00379F17
```

Note that the `RQ`s `domain_id` is ignored, and all `RP`s have a `domain_id` of `00`.