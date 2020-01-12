The DHW sensor (CS92 Wireless Cylinder Thermostat) will spontaneously broadcast `1260` packets with the latest DHW temperature:
```
053  I --- 07:045960 --:------ 07:045960 1260 003 000EA5
```

This is the DHW temperature displayed in the Evohome controller's UI.

### Payload Decode

| field |   |   |
| ------------------- | ------- | ----------------------------------- |
| unused | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | current temperature (degrees C) * 100       |
