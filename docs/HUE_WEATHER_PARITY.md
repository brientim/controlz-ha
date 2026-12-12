# ControlZ HA parity: multi-Hue, Hue API, weather

How **ControlZ HA** relates to ControlZ / ControlZHub / ControlZAndroid for multi-bridge Hue, CLIP/API, and weather.

## Product boundary

ControlZ HA is a **Home Assistant Lovelace plugin** (rooms and tiles over HA Areas). It does **not** talk to Hue bridges, run Signify certificate trust, open CLIP SSE, or call Open-Meteo.

| Layer | Owns Hue bridges / CLIP / Open-Meteo | Owns tile / Weather UI |
|-------|--------------------------------------|-------------------------|
| ControlZ / ControlZHub / ControlZAndroid | Yes (native) | Yes |
| Home Assistant integrations | Yes (Hue, Met.no, Open-Meteo HA, …) | — |
| **ControlZ HA** | **No** | **Yes** (via HA entities) |

```mermaid
flowchart TB
  subgraph own [ControlZ_Hub_Android]
    Clip[CLIP HTTPS trust SSE]
    MultiHue[N Hue bridges]
    OpenMeteo[Open-Meteo client]
  end
  subgraph ha [Home Assistant]
    HueInt[Hue integration]
    WxInt[Weather integrations]
    Entities[light sensor weather entities]
  end
  subgraph czha [ControlZ HA]
    Tiles[Rooms tiles Weather page]
  end
  Clip --> HueInt
  MultiHue --> HueInt
  OpenMeteo --> WxInt
  HueInt --> Entities
  WxInt --> Entities
  Entities --> Tiles
```

---

## Verdict

| Area | Parity | Notes |
|------|--------|-------|
| **Multi-Hue bridges** | Via HA | Pair each Hue bridge in Home Assistant; entities land in Areas. |
| **Hue API / trust / SSE / MotionAware CLIP** | Via HA | ControlZ HA only classifies HA `device_class` values. |
| **Weather** | Via HA `weather.*` | Weather page + Dashtop use HA forecasts; set `weather_entity` for Open-Meteo/Met.no/etc. |

---

## What ControlZ HA already presents

### Sensors (HA entity model)

In [`src/model.js`](../src/model.js):

- Motion-like: `device_class` ∈ `motion`, `occupancy`, `presence`, `moving` → motion tiles
- Temperature, humidity, **illuminance** (Light level), air quality, power, pressure → sensor tiles / Sensors page “By type”
- Battery and diagnostic entities stay on the maintenance path

Hue MotionAware CLIP types (`convenience_area_motion`, …) appear here **only if** the HA Hue integration exposes matching binary sensors (usually as occupancy/presence/motion).

### Weather

- [`src/weather-grid.js`](../src/weather-grid.js) + [`src/weather-model.js`](../src/weather-model.js): now, 24h, 7-day, sun from `sun.sun`
- `pickWeather(hass, weather_entity)` prefers the configured entity, else the first `weather.*` by id
- Dashtop clock/weather uses the same picker

Configure Open-Meteo (or Met.no, AccuWeather, …) as a **Home Assistant weather integration**, then optionally:

```yaml
strategy:
  type: custom:controlz-rooms
  weather_entity: weather.open_meteo   # example entity id from your HA install
```

---

## Operator checklist

1. **Multi-Hue:** In HA, add each Philips Hue bridge (Settings → Devices & services). Assign lights/sensors to Areas.
2. **Confirm entities:** Motion / occupancy / presence, temperature, illuminance show on the ControlZ Sensors page and room tiles.
3. **MotionAware:** If Bridge Pro areas do not appear, check whether HA created binary sensors for them; ControlZ HA cannot invent CLIP types.
4. **Weather:** Install a weather integration → set `weather_entity` if more than one exists → open the Weather page / Dashtop.

Dev harness: [`dev/fixture.js`](../dev/fixture.js) includes office illuminance and lounge occupancy so Light level and occupancy classification are exercised (`npm test`, `dev/harness.html`).

---

## Explicit non-goals

- Porting CLIP v2, Signify trust (Shadow/Enforce), or per-bridge SSE into this repo
- Embedding an Open-Meteo HTTP client in the Lovelace bundle
- BoM alerts, earthquakes, or weather automations (use HA automations / other integrations)
- Treating MotionAware CLIP resource names as first-class without HA entities

See also the sibling repos **ControlZHub** and **ControlZAndroid** (`docs/HUE_WEATHER_PARITY.md` in each) for the native CLIP / Open-Meteo stacks.
