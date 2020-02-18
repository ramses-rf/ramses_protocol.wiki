Request or return information from the OT bridge sent by controller every 5 min. Payload of response is the Control Setpoint temperature. 

In the case of an OpenTherm Bridge, this message is often followed by the 0x3220 message exchange.
```
067 RQ --- 01:187666 10:138822 --:------ 22D9 001 00
059 RP --- 10:138822 01:187666 --:------ 22D9 003 000C1C
```
Strictly speaking, this is not part of the OpenTherm protocol.

| **Payload decode:** |          |                                       |
| ------------------- | -------- | ------------------------------------- |
| unused              | \[0:2\]  | Unused (always 0)        |
| setpoint            | \[2:6\]  | Target temperature (degrees C / 100)     |



### Related Packets
* [`0x1FD4`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/1FD4:-OpenTherm-Ticker): OpenTherm Ticker
* [`0x22D9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/22D9:-Boiler-Setpoint): Boiler Setpoint
* [`0x3220`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/3220:-OpenTherm-Message): OpenTherm Message
