Request or return information from the OT bridge sent by controller every 5 min. Payload of response is the Control Setpoint temperature. This message is then followed by the 0x3220 message exchange.
```
067 RQ --- 01:187666 10:138822 --:------ 22D9 001 00
059 RP --- 10:138822 01:187666 --:------ 22D9 003 000C1C
```
Strictly speaking, this is not part of the OpenTherm protocol.

| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| Unknown             | \[0:2\]  | Unknown (always seems to be 0)        |
| Value on RP         | \[2:6\]  | Control setpoint temperature (degrees C) / 100     |



### Related Packets
* [`0x1FD4`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/1FD4:-OpenTherm-Ticker): OpenTherm Ticker
* [`0x22D9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/22D9:-OpenTherm-Setpoint): OpenTherm Setpoint
* [`0x3220`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/3220:-OpenTherm-Protocol): OpenTherm Protocol
