# Hourly rainfall and streamflow for 24 floods in the Liulin experimental catchment

This dataset contains 807 hourly records from 24 flood events between 1995 and 2023 in the Liulin experimental catchment, Hebei Province, China. Each event file contains rainfall at five gauges and discharge at the Liulin hydrological station.

## Finding an event

Start with [initial_tension_water_storage.csv](initial_tension_water_storage.csv). Each row lists the event number, six-digit event ID, hourly filename and initial catchment-mean tension water storage in millimetres. Import the event_id column as text to preserve leading zeros.

For example, the hourly records for event 03 (ID 950714) are in [03_950714.csv](03_950714.csv).

## Reading the hourly files

All times are in Beijing time (UTC+8). Timestamps use the format YYYY-MM-DD HH:MM.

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
