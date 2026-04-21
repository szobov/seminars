#

<!-- npx reveal-md --host 0.0.0.0 --port 5252 --highlight-theme github --theme solarized slides.md -o ouput.html -->

![logo](static/logo.png)<!-- .element: style="width: 50%" -->

Open-source physical operations platform

---

## Core Philosophy

Development-first experience.

Simple. Accessible. Complete.

---

### Resilient Plug & Play

- **Instant Discovery**
- **Hot-Swappable**
- **Auto-Resume**

---

### The Data Pipeline

Sensors -> RAM -> Station -> NormFS -> Cloud

---

### Station


![station](static/station.png)

---

- **Captures every byte**, all sensors
- **Datasets as views**, not copies
- **Full telemetry**: temps, currents, bus latency
- **Every second** searchable
- **Single Binary**
- **Source**: https://github.com/norma-core/norma-core

---

### NormFS 

High-performance Robotics-First Database written in Rust

Source: https://github.com/norma-core/normfs


---

### Robot & Sensor agnostic

- **Agnostic Design**: Works with diverse robots and sensors.
- **Cross-Platform**: Monitor via laptop, tablet, or smartphone.
- **Network Ready**: Operates over any connection, from WiFi to 5G.
- **Open Roadmap**: ROS2 layer, IP cameras, and OpenArm coming soon.

---

### Hardware

### Supported robots & sensors

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 40px;">

  <div style="padding: 24px 16px; border: 2px solid #657b83; border-radius: 12px; text-align: center;">
    <div style="font-size: 64px; line-height: 1;">🦾</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">LeRobot SO101</div>
  </div>

  <div style="padding: 24px 16px; border: 2px solid #657b83; border-radius: 12px; text-align: center;">
    <div style="font-size: 64px; line-height: 1;">🤖</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">ElRobot</div>
  </div>

  <div style="padding: 24px 16px; border: 2px solid #657b83; border-radius: 12px; text-align: center;">
    <div style="font-size: 64px; line-height: 1;">📷</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">UVC cameras</div>
  </div>

  <div style="padding: 24px 16px; border: 2px dashed #93a1a1; border-radius: 12px; text-align: center; opacity: 0.65;">
    <div style="font-size: 64px; line-height: 1;">📹</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">IP cameras</div>
    <div style="font-size: 14px; margin-top: 4px;">coming soon</div>
  </div>

  <div style="padding: 24px 16px; border: 2px dashed #93a1a1; border-radius: 12px; text-align: center; opacity: 0.65;">
    <div style="font-size: 64px; line-height: 1;">💪</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">OpenArm</div>
    <div style="font-size: 14px; margin-top: 4px;">coming soon</div>
  </div>

  <div style="padding: 24px 16px; border: 2px dashed #93a1a1; border-radius: 12px; text-align: center; opacity: 0.65;">
    <div style="font-size: 64px; line-height: 1;">🔌</div>
    <div style="font-weight: 600; margin-top: 12px; font-size: 20px;">ROS2 layer</div>
    <div style="font-size: 14px; margin-top: 4px;">coming soon</div>
  </div>

</div>

---

### Developer API

<div style="display: grid; grid-template-columns: 1fr 1.3fr; gap: 40px; align-items: center; margin-top: 40px;">

  <div style="display: flex; flex-direction: column; gap: 28px; text-align: left;">
    <div>
      <div style="font-size: 26px; font-weight: 600;">One API</div>
      <div style="font-size: 18px; opacity: 0.7;">Live + historical, same surface.</div>
    </div>
    <div>
      <div style="font-size: 26px; font-weight: 600;">Event bus</div>
      <div style="font-size: 18px; opacity: 0.7;">Subscribe, read, write.</div>
    </div>
    <div>
      <div style="font-size: 26px; font-weight: 600;">Protobuf</div>
      <div style="font-size: 18px; opacity: 0.7;">Fast, typed, consistent.</div>
    </div>
  </div>

<div>

```python
import asyncio
from station_py import new_station_client
from target.gen_python.protobuf.drivers.st3215 import st3215

async def main():
    client = await new_station_client("localhost", logger)
    client.follow("st3215/inference", entries_queue)

asyncio.run(main())
```

---

### Student program

Write to hello@normacore.dev with contact and project details and we can send you ElRobot set

---

### Links

<div style="display: flex; justify-content: center; gap: 40px; margin-top: 40px;">

  <div style="text-align: center;">
    <img src="./static/x.png" alt="X QR" style="width: 280px; height: 280px; background: white; padding: 12px; border-radius: 8px;">
    <div style="margin-top: 12px; font-size: 22px; font-weight: 600;">X</div>
    <div style="font-size: 16px; opacity: 0.75;">@norma_core_dev</div>
  </div>

  <div style="text-align: center;">
    <img src="./static/github.png" alt="GitHub QR" style="width: 280px; height: 280px; background: white; padding: 12px; border-radius: 8px;">
    <div style="margin-top: 12px; font-size: 22px; font-weight: 600;">GitHub</div>
    <div style="font-size: 16px; opacity: 0.75;">norma-core/norma-core</div>
  </div>

  <div style="text-align: center;">
    <img src="./static/linkedin.png" alt="LinkedIn QR" style="width: 280px; height: 280px; background: white; padding: 12px; border-radius: 8px;">
    <div style="margin-top: 12px; font-size: 22px; font-weight: 600;">LinkedIn</div>
    <div style="font-size: 16px; opacity: 0.75;">normacore</div>
  </div>

</div>
