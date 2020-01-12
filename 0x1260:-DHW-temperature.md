The DHW controller will broadcast a `1260` packet with the DHW temperature:
```
053  I --- 07:045960 --:------ 07:045960 1260 003 000EA5
```

| **Payload decode:** |         |                                     |
| ------------------- | ------- | ----------------------------------- |
| unknown             | \[0:2\] | always 00                           |
| temperature         | \[2:6\] | temperature (degrees C) * 100       |
