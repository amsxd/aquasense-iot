# AquaSense — Project Documentation Summary

IoT water-level monitoring and alert system. An HC-SR04 ultrasonic sensor
mounted above a container measures the distance to the water surface; an
ESP32 DevKit V1 converts it to a level percentage, drives three LEDs and a
buzzer locally, and publishes readings over Wi-Fi using MQTT. A live
dashboard displays the level, distance, LED/buzzer states, calibration, and
diagnostics.

## Links

- Dashboard: https://aqua-sense-iot.pages.dev/
- Repository: https://github.com/amsxd/aquasense-iot
- Demo video: added in Appendix E of the submitted documentation.

## Team

| # | Name | ID | Role |
|---|------|----|------|
| 1 | Ali Mohamed Refaat El-Mougy | 806523385 | Hardware assembly and wiring |
| 2 | Abdallah Mohamed Mohamed Elsayed | 812563625 | Dashboard and documentation |
| 3 | Ahmed Elsayed Mohamed Zwita | 812562263 | Testing and presentation support |
| 4 | Ahmed Mohamed Tawkl Dalal | 812556954 | Firmware logic and MQTT communication |
| 5 | Mohamed Mosbah Abdel Hady | 806528132 | Sensor mounting and calibration |

Supervised by Prof. Tamer Emara.

## Operating thresholds

- Red LED + buzzer — low level, 25% or less
- Blue LED — medium level, above 25% up to 60%
- White LED — high level, above 60%

## Architecture

Perception layer (HC-SR04) → Network layer (ESP32, Wi-Fi, MQTT) →
Processing layer (HiveMQ broker) → Application layer (Cloudflare Pages
dashboard).

## Live verification readings

- 84% at 4.9 cm — high level
- 9% at 13.9 cm — low level, red LED and buzzer active
- Calibration: empty 15 cm, full 3 cm

The complete 29-page documentation (design, implementation, testing,
security, user manual, circuit diagrams, and dashboard screenshots) is
submitted with the project; its Appendix A contains the complete dashboard
source code, also available in `dashboard/index.html` in this repository.
