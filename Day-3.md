# Day 3 · Thursday, 24 Dec 2026

**Theme:** Team work, prototyping STRYK

## Schedule
| Time | Session |
|---|---|
| Morning | Morning brief |
| 10:30 to 1:00 | Team work: Prototyping |
| 2:00 to 5:30 | Team work: Prototyping |
| Evening | GitHub updation |

<img src="https://github.com/MakersAsylumPrograms/IS_2026_W52_Cohort09_Team01/raw/main/Photos_Videos/Images/wiki_photos/day3_morning_brief.jpg" width="49%">

## What we worked on
- **Testing each part on its own** before putting them together:
  - FSR (force sensor) test: reading all 8 sensors on the ESP32.
  - I2C scanner: finding the IMU address on the bus.
  - IMU tests: tried the 7Semi IMU, MPU6050 and LSM6DSV16X to pick the one that works best.
- **First full code (v1):** read all FSRs and the IMU together on the bat unit.
- **Data collection:** hit balls on the bat to see what the FSR and IMU readings look like for good and bad hits.

## Problems and fixes
- Some sensors gave no reading at first: the I2C scanner helped us find the wiring and address issues.
- Different IMUs need different libraries and settings, so we tested them one by one.

## Next steps
- Make the bat talk to the wrist unit and show feedback on the display.

Code: [Code folder](https://github.com/MakersAsylumPrograms/IS_2026_W52_Cohort09_Team01/tree/main/Code)
