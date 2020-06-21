This is an interesting packet, and there is a lot going on.

Unlike most codes, this payload can be an array. In addition - and this is very rare - the message can extend beyond a single payload, thus requiring two packets; it may be worth reviewing the payload notes [here](https://github.com/Evsdd/The-Evohome-Protocol/wiki/Packet-structure#payload-packet-payload-and-nnn-length).


| **Payload decode:** |          |                                                         |
| ------------------- | -------- | ------------------------------------------------------- |
| Zone                | \[0:2\]  | Zone number (0-11)                                      |
| Zone Flags          | \[2:4\]  | To do (add bit flag decode)                             |
| Min                 | \[4:8\]  | Minimum temperature (value/100 = temperature degrees C) |
| Max                 | \[8:12\] | Maximum temperature (value/100 = temperature degrees C) |

### Related Packets
* [`000A`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/000A:-Zone-Configuration): Zone Configuration
* [`1F09`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/1F09:-System-Synchronization): System Synchronization
* [`2309`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/2309:-Zone-Setpoint): Zone Setpoint
* [`30C9`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/30C9:-Zone-Temperature): Zone Temperature
