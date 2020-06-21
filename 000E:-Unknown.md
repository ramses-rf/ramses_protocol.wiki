If you know more - please add some data here.

```
20:13:55.102 058  I --- 34:064023 --:------ 34:064023 000E 003 000014

13:28:56.851 045  I --- 34:092243 --:------ 34:092243 000E 003 000014
```
Seems to be part of a sequence when a Round Thermostat is powered on:
```
2020-05-08T13:28:56.713 045  I --- 34:092243 --:------ 34:092243 042F 008 0000578407580101
2020-05-08T13:28:56.810 045  I --- 34:092243 63:262142 --:------ 10E0 038 000001C8380A0...
2020-05-08T13:28:56.851 045  I --- 34:092243 --:------ 34:092243 000E 003 000014
...
2020-05-08T13:28:57.083 045  I --- 34:092243 --:------ 34:092243 1060 003 00FF01
2020-05-08T13:28:57.447 045  I --- 34:092243 --:------ 34:092243 3120 007 0070B0000000FF
```
### Related Packets
* [`000E`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/000E:-Unknown): Unknown (round thermostat startup)
* [`042F`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/042F:-Unknown): Unknown (round thermostat startup)
* [`1060`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/1060:-Device-Battery-Status): Battery Status
* [`10E0`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/10E0:-Device-Information): Device Information
* [`3120`](https://github.com/Evsdd/The-Evohome-Protocol/wiki/3120:-Unknown): Unknown (round thermostat startup)
