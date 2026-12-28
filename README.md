# Hourly rainfall and streamflow for 24 floods in the Liulin experimental catchment

This dataset contains 807 hourly records from 24 flood events between 1995 and 2023 in the Liulin experimental catchment, Hebei Province, China. Each event file contains rainfall at five gauges and discharge at the Liulin hydrological station. The records cover individual flood events and do not form a continuous time series.

## Finding an event

Start with [initial_tension_water_storage.csv](initial_tension_water_storage.csv). Each row links an event number (`event_no`) and six-digit identifier (`event_id`) to an hourly file (`hourly_file`) and gives the initial catchment-mean tension water storage in millimetres. Read `event_id` as text to preserve leading zeros.

For example, event 03 has identifier `950714` and hourly observations in [03_950714.csv](03_950714.csv).

## Reading the hourly files

All times are in Beijing time (UTC+8). Timestamps use the format `YYYY-MM-DD HH:MM`.

| Column | Meaning |
| --- | --- |
| `event_hour` | Hourly row number within each event, starting at 1 |
| `rainfall_period_end_BJT` | End of the hourly rainfall accumulation period |
| `Shentou_rainfall_mm` | Hourly rainfall at Shentou (mm) |
| `Pusaling_rainfall_mm` | Hourly rainfall at Pusaling (mm) |
| `Anshang_rainfall_mm` | Hourly rainfall at Anshang (mm) |
| `Renzhuang_rainfall_mm` | Hourly rainfall at Renzhuang (mm) |
| `Liulin_rainfall_mm` | Hourly rainfall at Liulin (mm) |
| `discharge_time_BJT` | Time of the discharge observation |
| `Liulin_discharge_m3_s` | Discharge at the Liulin hydrological station (m³/s) |

**Time alignment.** In [21_220808.csv](21_220808.csv) and [22_220810.csv](22_220810.csv), the rainfall period ends one hour after the discharge timestamp in the same row. In the other 22 files the two timestamps coincide. Use both timestamp columns when aligning rainfall and discharge.
