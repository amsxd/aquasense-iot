# AquaSense

IoT water-level monitoring and alert system.

An ESP32 DevKit V1 reads an HC-SR04 ultrasonic sensor mounted above a water container, computes the water level, drives red/blue/white LEDs and a buzzer (red LED + buzzer at low level), and publishes readings over MQTT. The Arabic RTL dashboard shows the live level, distance, output states, calibration, activity and sensor diagnostics.

- Dashboard: https://aqua-sense-iot.pages.dev/
- Dashboard source: `dashboard/index.html`
- Demo video script: `docs/video-script.md`

## Output logic

| Level | Output |
|---|---|
| ≤ 25% | Red LED + buzzer |
| 25–60% | Blue LED |
| > 60% | White LED |

## MQTT topics

- `aquasense/tank1/ultrasonic`
- `aquasense/tank1/status`
- `aquasense/tank1/alerts`
