# Day 4 · Friday, 25 Dec 2026

**Theme:** Team work with external mentors

## Schedule
| Time | Session |
|---|---|
| Morning | Morning brief |
| Day | Team work with external mentors |

<img src="https://github.com/MakersAsylumPrograms/IS_2026_W52_Cohort09_Team01/raw/main/Photos_Videos/Images/wiki_photos/day4_morning_session.jpg" width="40%">

## What we worked on
- Showed our prototype to the external mentors and took their feedback.
- **Code v2:** wrote Bat_Final and Wrist_Final.
  - The bat unit finds **where** the ball hit (from the 8 FSRs) and **how fast** the bat was swung (from the IMU).
  - The bat sends each shot to the wrist unit using **ESP-NOW** (wireless, no WiFi router needed).
  - The wrist unit (XIAO ESP32C3 + SH1106 OLED) shows the result straight after the shot.
- Tested the bat and wrist units together.

## Next steps
- Add an app to save every shot and show progress.
- Design a case to protect the electronics on the bat.

Code: [Code folder](https://github.com/MakersAsylumPrograms/IS_2026_W52_Cohort09_Team01/tree/main/Code)
