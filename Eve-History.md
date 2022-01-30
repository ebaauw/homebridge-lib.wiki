Eve accessories maintain historic sensor data, which the Eve app displays as graphs.
Technically, the accessory includes a custom `History` (007) service.

UUID | Characteristic | rw | Description
-- | -- | -- | --
112 | `ResetTotal` | rw | Reset the counter (for total consumption, times opened, etc).<br>The value is the timestamp of the reset.
116 | `HistoryStatus` | r | Indicates to the Eve app that history is available.
117 | `HistoryEntries` | r | Reports the history entries to the Eve app.
11C | `HistoryRequest` | w | Used by Eve app to indicate which history entries it wants.
11D | `SetConfig` | w |
11E | ? | rw | Used for firmware updates.
158 | ? | rw | On Eve Thermo
121 | `SetTime` | rw | Used by the Eve app to sync the accessory time.
131 | `GetConfig` | r |

All characteristics use little-endian integer values.
Timestamps are 32-bit integer values, the number of seconds since 2001/01/01, or since a reference time or time of last reset.

### Timestamps
Timestamps are UINT32 values, 

### Tags

Tag | Len | Quantity | Unit | Characteristic
-- | -- | -- | -- | --
01 | 2 | Temperature | 0.01°C | `CurrentTemperature`
02 | 2 | Humidity | 0.01% | `CurrentRelativeHumidity`
03 | 2 | Air Pressure | 0.1 hPa | `AirPressure` (10F)
04 | 2 | VOC Level | ppb | `VOCLevel` (10B)
05 |   | PowerApparent | |
06 | 1 | Door | | `ContactDetected`
07 | 2 | Power | 0.01W | `CurrentConsumption` (10D)
08 |   | WaterFlow | |
09 |   | WaterTemperature | |
0A |   | WaterEnergy | |
0B |   | PowerWatt | |
0C | 2 | Voltage | 0.01V | `Voltage` (10A)
0D |   | PowerCurrent | |
0e |   | PowerOnOff | |
0f |   | VOCHeatSense | |
10 |   | ValvePercent | |
11 |   | TargetTemperature | |
12 |   | ThermoTarget | |
13 |   | Motion | |
14 |   | Switch | |
15 |   | PowerOnOff2 | |
16 |   | SmokeDetected | |
17 |   | CurrentPosition | |
18 |   | TargetPosition | |
19 |   | PositionState | |
1A |   | ObstructionDetected | |
1B |   | SmokeDetectorStatus | |
1C |   | MotionActive | |
1D |   | OpenWindow | |
1E |   | ? | |
1F |   | InUse | |
20 |   | WindowState | |
21 |   | PotState | |
22 |   | VOC Density | µg/m³ | `VOCDensity`
23 | 2 | BatteryLevelMillivolts | |
24 |   | StatelessSwitchEvent | |
25 | 1 | BatteryLevelPercent | |
26 |   | Lock | |
27 | 1 | AirPressureChange | |
28 | 1 | AirQuality | *) | `AirQuality`
29 | 1 | ? | |
2F | 1 | ? | |

*) See Air Quality below

### Fingerprints
`HistoryStatus` (116) contains a fingerprint indicating what quantities are included in the history for the accessory.
This fingerprint consists of a byte for the number of quantities, followed by a tag/length-pair per quantity.

Device | Year | Gen | Fingerprint
-- | -- | -- | --
Eve Door & Window | 2015 | 1 |
Eve Door & Window | 2020 | 3 | `01 0601`
Eve Energy (EU) | 2015 | 1 |
Eve Energy (EU) | 2020 | 4 | `06 0B02 0C02 0D02 0702 0E01 0102`*
Eve Light Switch | ? | ? | `0E01`
Eve Motion | ? | ? | `01 1C01` 
Eve Room | 2018 | 2 | `07 0102 0202 2202 2901 2501 2302 2801`
Eve Room | 2021 | 3 | `07 0102 0202 2202 2801`
Eve Thermo | 2020 | 4 | `06 0102 1102 1001 1201 1D01 2302`
Eve Weather | 2021 | 2 | `05 0102 0202 0302 2701 2F01`

*) Periodic entries use a bitmap of 0x2F, excluding tag `0E`.  Event entries when switching the smart plug use a bitmap of 0x10, only including `0E`.  The value for tag `01` doesn't seem to be the temperature.
