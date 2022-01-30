Eve accessories maintain historic sensor data, which the Eve app displays as graphs.
Technically, the accessory includes a custom `History` (007) service.

UUID | Characteristic | rw | Description
-- | -- | -- | --
112 | `ResetTotal` | rw | Reset the counter (for total consumption, times opened, etc).<br>The value is the timestamp of the reset.
116 | `HistoryStatus` | r | Indicates to the Eve app that history is available.
117 | `HistoryEntries` | r | Reports the history entries to the Eve app.
11C | `HistoryRequest` | w | Used by Eve app to indicate which history entries it wants.
11D | | |
11E | | |
121 | `SetTime` | rw | Used by the Eve app to sync the accessory time.
131 | | |

| `ConfigRequest` | w |
| `ConfigResponse` | r |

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
This fingerprint consists of a byte for the number of quantities, followed by a tag, length pair per quantity.

Device | Gen | Fingerprint
-- | -- | --
Eve Door | 3 | `01 0601`
Eve Energy (EU) | 4 | `06 0B02 0C02 0D02 0702 0E01 0102`
Eve Room | 2 | `07 0102 0202 2202 2901 2501 2302 2801`


## AirQuality
There are many different pollutants that influence air quality:
gasses like: carbon-monoxide (CO), carbon-dioxide (CO<sub>2</sub>), or volatile organic compounds (VOC); or particles with a diameter of less than 2.5 µm (PM<sub>2.5</sub>) or 10 µm (PM<sub>10</sub>).

An air quality sensor measures one or more pollutants.
Each pollutant is reported by level (usually in ppb), or by density (usually in µg/m³).
These quantities are obviously related, but the conversion depends on the pollutant as well as on the air temperature.

Different pollutants have different threshold values for air quality levels.
Worse: different authorities use different thresholds and even different levels.

In HomeKit, `AirQuality` summarises the quality of the air into one of five levels: _Excellent_, _Good_, _Fair_, _Inferior_, _Poor_.
Depending on the pollutant, HomeKit includes a characteristic for the level or for the density.

### Eve Room
The Eve Room measures Volatile organic compounds (VOC).

The first generation Eve Room reports the level in ppb.
It uses the custom `VOCLevel` (10B), with values from 5 to 5000, in steps of 5.
This corresponds to history tag `04`.

The second and third generation report the density in µg/m³.
They use `VOCDensity`. which corresponds to history tag `22`.
The Eve app still displays the level in ppb instead of the density in µg/m³.
The level is computed by multiplying the density by 4.57, assuming a temperature of 20°C.

`AirQuality` corresponds to history tag `28`.
It is derived from VOC Level or VOC density:

Value | Description | Stars | VOC level<br>ppb | VOC density<br>µg/m³
-- | -- | -- | -- | --
1 | Excellent | 5 | 1 - 119 | 5 - 545
2 | Good | 4 | 120 - 199 | 550 - 910
3 | Fair | 3 | 200 - 359 | 915 - 1640
4 | Inferior | 2 | 360 - 719 | 1645 - 3285
5 | Poor | 1 | 720 - | 3290

### IKEA Starkvind
The IKEA Starkvind air purifier measures PM<sub>2.5</sub> density in µg/m³.