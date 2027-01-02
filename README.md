# AquaSense

**IoT water-level monitoring and alert system** — live level, distance, and
alerts from an ESP32 and an ultrasonic sensor, in the browser.

![AquaSense prototype](dashboard/aquasense.jpg)

**Live dashboard:** https://aqua-sense-iot.pages.dev/

## How it works

An HC-SR04 ultrasonic sensor mounted above a container measures the distance
to the water surface without contact. An ESP32 DevKit V1 converts the
distance to a level percentage, drives three LEDs and a buzzer locally, and
publishes readings over Wi-Fi using MQTT. The dashboard subscribes to the
same topics over MQTT over WebSocket and renders the live state: level,
distance, board status, level history, LED/buzzer states, calibration, and
sensor diagnostics.

## Output logic

| Level | Output |
|---|---|
| 25% or less | Red LED + buzzer (low-level alert) |
| Above 25% up to 60% | Blue LED |
| Above 60% | White LED |

## Architecture

Perception layer (HC-SR04) → Network layer (ESP32, Wi-Fi, MQTT) →
Processing layer (HiveMQ broker) → Application layer (Cloudflare Pages
dashboard).

## MQTT topics

- `aquasense/tank1/ultrasonic` — distance, level, LED and buzzer states (JSON)
- `aquasense/tank1/status` — board online status
- `aquasense/tank1/alerts` — low-level, normal, and tank-full alerts

## Repository layout

- `dashboard/` — live dashboard source (single-file HTML, deployed on
  Cloudflare Pages)
- `docs/documentation.md` — project documentation summary, team, and
  verification readings
- `docs/video-script.md` — demo video script

## Team

| Name | Role |
|---|---|
| Ali Mohamed Refaat El-Mougy | Hardware assembly and wiring |
| Abdallah Mohamed Mohamed Elsayed | Dashboard and documentation |
| Ahmed Elsayed Mohamed Zwita | Testing and presentation support |
| Ahmed Mohamed Tawkl Hamed | Firmware logic and MQTT |
| Mohamed Mosbah Abdel Hady | Sensor mounting and calibration |

Supervised by Prof. Tamer Emara.
