# Lab 5: Multi-Sensor IoT Dashboard

## System Overview
A multi-sensor IoT pipeline where temperature, humidity, and light data flows from a socket connection through MQTT to a live Grafana dashboard.

```
socket_sensor.py → (TCP Socket) → edge_device.py → (MQTT) → broker → Grafana
```

## Sensors Used
- **Temperature** — random value between 20–35°C
- **Humidity** — random value between 40–80%
- **Light** — random value between 100–1000 lux

## MQTT Topics
| Sensor      | Topic                         |
|-------------|-------------------------------|
| Temperature | savonia/ahmedDaba/temperature |
| Humidity    | savonia/ahmedDaba/humidity    |
| Light       | savonia/ahmedDaba/light       |

## Broker
`broker.emqx.io` — Port `1883`

## Dashboard Layout
```
-------------------------------------
| Temperature Graph (Time series)   |
-------------------------------------
| Humidity (Gauge) | Light (Gauge)  |
-------------------------------------
| Temperature Status (Stat)         |
-------------------------------------
```

![Dashboard Screenshot](screenshot.png)

### Panel Explanations
- **IoT Temperature Monitor** — time series graph showing temperature changes over time
- **Humidity** — gauge showing current humidity level (40–80%)
- **Light** — gauge showing current light intensity (100–1000 lux)
- **Temperature Status** — stat panel showing the latest temperature value at a glance

## How to Run
1. `python edge_device.py`
2. `python socket_sensor.py`
3. Open Grafana at `http://localhost:3000`

## Reflection Question
**Why do we separate each sensor into a different MQTT topic?**  
Each topic acts as its own data channel. This allows subscribers to listen only to the data they need, making the system more modular, scalable, and easier to debug. It also allows different Grafana panels or services to subscribe independently to only relevant data.

## Learning Outcomes
- Designed a multi-sensor IoT pipeline
- Published structured data to multiple MQTT topics
- Built a 4-panel Grafana monitoring dashboard
