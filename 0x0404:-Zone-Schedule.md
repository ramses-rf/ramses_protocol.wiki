The controller will respond to a `RQ` / `0404` with the schedule for that zone:
```
095 RQ --- 18:013393 01:145038 --:------ 0404 007 00200008000100
045 RP --- 01:145038 18:013393 --:------ 0404 048 0020000829010568816DD1BD0D02310C0560E79F13052B6...
```
All `RQ` packets consist of only 7-byte **header**, while `RP` packets are variable-length, also with a 7-byte header and the remaining bytes making up a **fragment** of the message.

This message is large, and will usually require a sequence of 3-5 `RP` packets to obtain all the fragments needed to obtain a zone's schedule - the first `RP` will indicate the number of these packets. 

### Payload header
All `RQ` packets are 7 bytes long (see above), and consist only of a header in this form (edited for readability):
```
00-200008-00-01-00
```
|           | **field name**      |  **RQ**            |
| --------- | ------------------- | ------------------ |
|  `[0:2]`  | zone_idx            | `00` to `0B`        |
|  `[2:8]`  | unknown_0           | always `200008`    | 
|  `[6:8]`  | fragment_length     | `00` for all `RQ`s, up to `29` (hex) for `RP`s |
|  `[8:10]` | fragment_ordinal    | from `01` to total_fragments |
| `[12:14]` | total_fragments     | but is `00` for first `RQ`| 

`RP` packets have the same header format, which will provide the total fragments for that zone's schedule (above, the fragment is 29 bytes long, and begins `68816DD1BD0...`):
```
00-200008-29-01-05 68816DD1BD0...
```

Subsequent `RQ` packets must have the total fragments set correctly, as well as the fragment number, otherwise they will be ignored. So the complete exchange of `RQ` / `RP` packets for zone 0 would be (payloads edited for readability):
```
095 RQ --- 18:013393 01:145038 --:------ 0404 007  00 200008 00 01-00
045 RP --- 01:145038 18:013393 --:------ 0404 048  00 200008 29 01-05 68816DD1BD0D02310C0560E79F13052B6...
095 RQ --- 18:013393 01:145038 --:------ 0404 007  00 200008 00 02-05
045 RP --- 01:145038 18:013393 --:------ 0404 048  00 200008 29 02-05 A42BEEC9F1273B44ED6CCB770FC4CED51...
095 RQ --- 18:013393 01:145038 --:------ 0404 007  00 200008 00 03-05
045 RP --- 01:145038 18:013393 --:------ 0404 048  00 200008 29 03-05 1BB833CBA46BE0AE729F49D7C0E5FDAAB...
095 RQ --- 18:013393 01:145038 --:------ 0404 007  00 200008 00 04-05
045 RP --- 01:145038 18:013393 --:------ 0404 048  00 200008 29 04-05 3BB13AE93A655E0797F7AB6EDB8187DB7...
095 RQ --- 18:013393 01:145038 --:------ 0404 007  00 200008 00 05-05
045 RP --- 01:145038 18:013393 --:------ 0404 042  00 200008 06 05-05 C9E63E
```

It is clear that the last `RP` is the end of the sequence of fragments because it is fragment 5 of 5.  Note also that fragment_length is less that 29 (although the last fragment _could_ be exactly 29 bytes long).

### Payload fragments

The fragments, once concatenated into a complete block, can be inflated using **zlib**, and decoded thus:
```python
fragments = ["6881...", "A42B...", "1BB8...", "3BB1...", "C9E63E"]
message = zlib.decompress(bytearray.fromhex("".join(fragments)))

for i in range(0, len(message), 20)]:
    (zone, day, time, temp, unk) = struct.unpack("<xxxxBxxxBxxxHxxHH", [message[i : i + 20])
    print(
        "ZONE={0:d} DAY={1:d} TIME={2:02d}:{3:02d} TEMP={4:.2f}".format(
            zone + 1, day + 1, *divmod(time, 60), temp / 100
        )
    )
```

to be completed...







| **Payload decode:** |           |                                                                                                                           |
| ------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------- |
| Zone                | \[0:2\]   | Zone number (0-11)                                                                                                        |
| Message Number      | \[10:12\] | (1-n)                                                                                                                     |
| Message Total       | \[12:14\] | (0=first request, n=Total messages)                                                                                       |
| Schedule            | \[14:55\] | Zlib compressed weekly setpoints (variable package length, max = 41). To do (add info on uncompressed setpoint structure) |
