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
This fingerprint consists of a byte for the number of quantities, followed by a tag, length pair per quantity.

Device | Gen | Fingerprint
-- | -- | --
Eve Door | 3 | `01 0601`
Eve Energy (EU) | 4 | `06 0B02 0C02 0D02 0702 0E01 0102`
Eve Room | 2 | `07 0102 0202 2202 2901 2501 2302 2801`


### AirQuality
The first generation Eve Room uses `VOCLevel` (10B), which reports VOC level in ppb, from 5 to 5000, in steps of 5.  This corresponds to history tag `04`.

The second and third generation Eve Room use `VOCDensity`, which reports VOC density in µg/m³.  This corresponds to history tag `22`.
The Eve app displays the level in ppb instead of the density in µg/m³.
The level is computed by multiplying the density by 4.57, assuming a temperature of 20°C.

`AirQuality` corresponds to history tag `28`.
It is derived from VOC Level of VOC density:

Value | Description | Stars | ppb | µg/m³
-- | -- | -- | -- | --
1 | Excellent | 5 | 1 - 119 | 5 - 545
2 | Good | 4 | 120 - 199 | 550 - 910
3 | Fair | 3 | 200 - 359 | 915 - 1640
4 | Inferior | 2 | 360 - 719 | 1645 - 3285
5 | Poor | 1 | 720 - | 3290