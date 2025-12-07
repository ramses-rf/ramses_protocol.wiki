# [Introduction][home]
* [Packet Structure][pkt_struct]
* [Packet Validation][pkt_valids]
* [Data Structures][pkt_fields]

# Zone Types
* [Electric Zone][Electric]

# Device Types
* [07/CS92: DHW Sensor][CS92]
* [13/BDR91: Relay][BDR91]
* [04/HR92: TRV](Device-04:-HR92-TRV)

# Common Codes
* [`0001` RF Check][0001]
* [`0004` Zone name][0004]
* [`0008` Relay demand][0008]
* [`0009` Relay failsafe][0009]
* [`000A` Zone config][000A]
* [`000C` Zone actuators][000C]
* [`0016` RF signal test][0016]
* [`0100` Localisation][0100]
* [`0404` Zone schedule][0404]
* [`0418` System fault][0418]
* [`1030` Mix zone config][1030]
* [`1060` Battery state][1060]
* [`10A0` DHW setpoint][10A0]
* [`10E0` Device info][10E0]
* [`1100` Boiler relay info][1100]
* [`1260` DHW temperature][1260]
* [`12B0` Window sensor][12B0]
* [`1F09` System Sync][1F09]
* [`1F41` DHW mode][1F41]
* [`1FC9` RF bind][1FC9]
* [`1FD4` Opentherm ticker][1FD4]
* [`22C9` UFH setpoint][22C9]
* [`22D9` Boiler setpoint][22D9]
* [`2309` Zone setpoint][2309]
* [`2349` Setpoint override][2349]
* [`2E04` Controller mode][2E04]
* [`30C9` Zone temperature][30C9]
* [`313F` System datetime][313F]
* [`3150` Heat demand][3150]
* [`3220` Opentherm message][3220]
* [`3B00` Actuator sync][3B00]
* [`3EF0` Actuator info][3EF0]
* [`3EF1` Actuator unknown][3EF1]

# Other Codes
* [`0002` External sensor][0002]
* [`0005` Zone management][0005]
* [`0006` Schedule sync][0006]
* [`000E` Unknown][000E]
* [`01D0` Unknown][01D0]
* [`01E9` Unknown][01E9]
* [`042F` Unknown][042F]
* [`1280` Outdoor humidity][1280]
* [`1290` Outdoor temp][1290]
* [`12A0` Indoor humidity][12A0]
* [`2249` Now/next setpoint][2249]
* [`22D0` UFH unknown][22D0]
* [`22F1` Ventilation unit command][22F1]
* [`22F3` Ventilation unit temp. high][22F3]
* [`2389` Unknown][2389]
* [`2D49` Unknown][2D49]
* [`3120` Unknown][3120]
* [`31D9` HVAC Unknown][31D9]
* [`31DA` HVAC Unknown][31DA]
* [`31E0` HVAC Unknown][31E0]

[home]:       https://github.com/Evsdd/The-Evohome-Protocol/wiki
[pkt_struct]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/Packet-structure
[pkt_valids]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/Packet-validation
[pkt_fields]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/Decoding-Data-Fields

[0001]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0001:-RF-Unknown
[0002]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0002:-External-Sensor
[0004]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0004:-Zone-Name
[0005]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0005:-Zone-Management
[0006]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0006:-Schedule-Synchronisation
[0008]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0008:-Relay-Heat-Demand
[0009]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0009:-Relay-Failsafe
[000A]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/000A:-Zone-Configuration
[000C]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/000C:-Zone-Actuators
[000E]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/000E:-Unknown
[0016]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0016:-RF-Signal-Test
[0100]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0100:-Localisation-(language)
[01D0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/01D0:-Unknown
[01E9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/01E9:-Unknown
[0404]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0404:-Zone-Schedule
[0418]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/0418:-System-Fault-Log
[042F]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/042F:-Unknown
[1030]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1030:-Mixing-Zone-Valve-Configuration
[1060]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1060:-Device-Battery-Status
[10A0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/10A0:-DHW-Cylinder-Setpoint
[10E0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/10E0:-Device-Information
[1100]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1100:-Boiler-Relay-Information
[1260]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1260:-DHW-Cylinder-Temperature
[1280]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1280:-Indoor-Temperature
[1290]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1290:-Outdoor-Temperature
[12A0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/12A0:-Indoor-Humidity
[12B0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/12B0:-Window-Sensor
[1F09]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1F09:-System-Synchronization
[1F41]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1F41:-DHW-Operating-Mode
[1FC9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1FC9:-RF-Bind
[1FD4]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/1FD4:-OpenTherm-Ticker
[2249]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2249:-Unknown
[22C9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/22C9:-UFH-Setpoint
[22D0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/22D0:-UFH-Unknown
[22D9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/22D9:-Boiler-Setpoint
[22F1]: https://github.com/zxdavb/ramses_protocol/wiki/22F1:-Ventilation-unit-command
[22F3]: https://github.com/zxdavb/ramses_protocol/wiki/22F3:-Ventilation-unit-temp.-high
[2309]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2309:-Zone-Setpoint
[2349]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2349:-Setpoint-Override
[2389]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2389:-Unknown
[2D49]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2D49:-Unknown
[2E04]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/2E04:-Controller-Mode
[30C9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/30C9:-Zone-Temperature
[3120]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/3120:-Unknown
[313F]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/313F:-System-Date-&-Time
[3150]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/3150:-Zone-Heat-Demand
[31D9]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/31D9:-HVAC-Unknown
[31DA]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/31DA:-HVAC-Unknown
[31E0]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/31E0:-HVAC-Unknown
[3220]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/3220:-OpenTherm-Message
[3B00]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/3B00:-Actuator-Sync
[3EF0]: https://github.com/zxdavb/ramses_protocol/wiki/3EF0:-Actuator-State
[3EF1]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/3EF1:-Actuator-Unknown

[BDR91]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/Device-13:-BDR91-Relay
[CS92]:  https://github.com/Evsdd/The-Evohome-Protocol/wiki/Device-07:-CS92-DHW-Sensor

[Electric]: https://github.com/Evsdd/The-Evohome-Protocol/wiki/Creating-an-Electric-Heat-Zone