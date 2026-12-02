<h1 align="center">🏠 Intelligent HVAC</h1>

<p align="center">
  <b>Your thermostat follows a schedule. Your house follows physics.<br>
  Intelligent HVAC learns the physics.</b>
</p>

<p align="center"><i>Made by a human, with AI, so machines serve human needs.</i></p>

<p align="center">
  <img alt="Home Assistant" src="https://img.shields.io/badge/Home%20Assistant-custom%20integration-41BDF5?logo=home-assistant&logoColor=white">
  <img alt="Release" src="https://img.shields.io/github/v/release/JHenzi/IntelligentHVAC?include_prereleases&sort=semver">
  <img alt="IoT class" src="https://img.shields.io/badge/iot__class-local__polling-green">
  <img alt="Cloud" src="https://img.shields.io/badge/cloud-none-lightgrey">
  <a href="https://github.com/JHenzi/IntelligentHVAC/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/JHenzi/IntelligentHVAC/actions/workflows/tests.yml/badge.svg"></a>
  <a href="https://github.com/JHenzi/IntelligentHVAC/actions/workflows/validate.yml"><img alt="Validate" src="https://github.com/JHenzi/IntelligentHVAC/actions/workflows/validate.yml/badge.svg"></a>
  <a href="https://hacs.xyz"><img alt="HACS" src="https://img.shields.io/badge/HACS-custom-orange"></a>
</p>

<p align="center">
  <img src="documentation/images/dashboard.png" alt="Intelligent HVAC dashboard" width="900">
</p>

## 🌅 Imagine waking up and it's already warm

You said you wanted **70°F at 7:00 AM**. That's all you did.

Overnight the house relaxed to a cool setback, as deep as tonight's weather allows: on a mild night it simply coasts and the furnace never runs; on a cold night it holds back only as far as the furnace can make up by morning. Then, at exactly the right minute (not "5 AM, just in case"), the heat came on, because Intelligent HVAC *knows how long **your** house takes to climb from 65°F to 70°F at today's outdoor temperature*. You wake up to 70°F.

In summer it flips: on a cool night it tells you to **open the windows** and lets the AC rest, then holds comfort early on mornings that are about to turn hot. Same brain, different season — and a daily forecast check switches the mode for you.

## 🤔 Why not just use the thermostat's "learning" mode?

"Smart" and "learning" thermostats mostly learn *your schedule*, and what they learn lives in someone else's cloud. Logins get blocked, APIs go away, and what they know about your house is never exposed to you.

Intelligent HVAC learns something different and more useful — **your house's physics** — and keeps all of it local, visible, and usable in your own automations.

---

Intelligent HVAC is a Home Assistant custom integration that learns a thermal model of your specific home from your own recorder history — how fast it heats, how fast it cools, how quickly it leaks heat outdoors — and turns that model into sensors and smart setpoints.

No cloud. No guesswork. No hard-coded "start heating at 6 AM". Just *"it takes this house 38 minutes to gain 5°F at the current outdoor temperature, so start at 6:22."*

## ✨ What it does

- 🧠 **Learns from the history you already have.** Pulls as much recorder history as exists and starts learning immediately — no two-week waiting period.
- 📐 **Models four kinds of thermal behaviour:** active heating, active cooling, passive heat loss, and passive heat gain.
- 🎯 **Answers the questions automations care about:** *How long to recover 5°F? Can the AC keep up today? When should I start pre-cooling?*
- ⏰ **A smart start that watches the night unfold.** The heat-up time is planned from where the house will *actually* be at dawn: your real setpoint, the indoor and outdoor temperatures, and how fast the house is losing heat tonight. It re-plans every 5 minutes, then locks in shortly before the start so it never drifts late.
- 🌙 **A setback sized to tonight's weather.** You choose the coolest you're comfortable with; on cold nights the setback is raised to the lowest temperature your furnace can recover from in the time you allow, using the forecast overnight low.
- 📊 **Measures its own savings.** A savings sensor estimates each night's furnace minutes saved, from your house's own heating fingerprint.
- 📏 **Learns from every morning.** Each heat-up is timed against the prediction. The running ratio of actual to predicted corrects both the start time and the setback, so the plan converges on your actual furnace.
- 🌬️ **Knows when to do nothing.** Cool night and the house is already shedding heat? It tells you to open the windows or coast instead of burning AC.
- 📈 **Honest about uncertainty.** Every fit is backtested against your own past heat-ups; confidence is driven by the measured error in minutes.
- 🔌 **Works with Ecobee and HomeKit thermostats** — anything exposing `hvac_action` and `current_temperature`. See [COMPATIBILITY.md](documentation/COMPATIBILITY.md).
- 🏡 **Stays local.** Everything runs inside Home Assistant.

## 🚀 Installation

Two parts: the **integration** (learns the model, provides sensors) and the **comfort package** (the helpers and automations that act on it — wake-up time, setbacks, morning heat-up). You want both.

### 1. The integration

**HACS (custom repository):** HACS → ⋮ → *Custom repositories* → `https://github.com/JHenzi/IntelligentHVAC`, category *Integration* → install → restart.

**Manual:** copy `custom_components/intelligent_hvac/` from this repo into `config/custom_components/` → restart.

Then **Settings → Devices & Services → Add Integration → Intelligent HVAC**:

| Option | Description | Default |
|---|---|---|
| Climate entity | Your thermostat | — |
| Indoor temperature sensors | One or more, optionally weighted | — |
| Outdoor temperature source | Sensor, climate, or weather entity | — |
| Training days | History to learn from | 30 |
| Sampling interval | Canonical timestep | 5 min |
| Comfort cooling temp | Target when cooling | 72°F |
| Night setback temp | Relaxed overnight target | 74°F |
| Max pre-cool offset | How far below comfort pre-cooling may go | 2°F |
| Pre-cool lead time | Minutes of lead | 60 |
| Night window | Start / end | 22:00 / 07:00 |

### 2. The comfort package

Adds the helpers and automations. Five minutes: [packages/README.md](packages/README.md).

### 3. The dashboard (optional, recommended)

A ready-made dashboard ships in [`dashboards/intelligent_hvac_dashboard.yaml`](dashboards/intelligent_hvac_dashboard.yaml). It uses core cards only, so no HACS frontend cards are needed.

1. **Settings → Dashboards → Add dashboard** → *New dashboard from scratch* → open it.
2. **⋮ → Edit dashboard → ⋮ → Raw configuration editor**, replace everything with the file's contents, and save.
3. Using a different thermostat than `climate.thermostat`? Find & replace it.

What you get:

- **Tonight**: the plan as a timeline (setback, heat-up, wake-up) and the gauges behind it.
- **Controls**: *Pause / Resume* for everything that changes your thermostat, and each automation with a one-line note on what it does and when it last ran.
- **Settings**: wake-up time, target, heat-up limits, setback minimum and longest heat-up (with tonight's calculated setback), and season-switch thresholds.
- **What it has learned**: when the model last refit, how much it has seen (heat-ups, AC runs, coasting), heating power, heat loss, backtest error in minutes. A 7-day heat-up / cool-down chart sits under Controls. Mild nights with no heating still teach heat loss.
- **Smart cooling**: summer advice and the cooling sensors.

More in [dashboards/README.md](dashboards/README.md).

> **Heads up:** the model needs some history to be trustworthy. Check *Thermal Model Confidence* — below ~50% treat the output as a preview.

## 📊 Sensors

| Sensor | Tells you |
|---|---|
| Thermal Model Status | Whether the model is trained |
| Thermal Model Confidence | How much to trust the model (0–100%) |
| Learned Indoor Temperature | Composite of your indoor sensors |
| Heating Rate at 32°F | How fast the home heats in the cold |
| Cooling Rate at 75°F | How fast the home cools |
| Passive Decay Rate at 32°F | Heat loss with the HVAC off |
| Passive Gain Rate at 75°F | Heat gain with the HVAC off |
| Time to Target 5°F Heat / Cool | Minutes to move 5°F at current conditions |
| Time to Drop 5°F Passive | How long the house takes to drift down on its own |
| Cooling Holding Margin | Net cooling headroom in °F/hr — can the AC outrun the heat load? |
| Pre-cool Lead Time | Minutes needed to get back to comfort |
| Recommended Cooling Setpoint | What Intelligent HVAC wants the thermostat at |
| Cooling Strategy | *Why* — see below |

### 🩺 Diagnostics

Each value is its own sensor with long-term statistics, so you can graph it over months and seasons.

| Sensor | Tells you |
|---|---|
| Heating Fingerprint | Minutes of heating per heating degree day (65°F base). Your house's fingerprint: if it creeps up from one season to the next, something got worse (a failing seal, a dirty filter) |
| Heating Fingerprint 60 Days | The same, fitted on the last 60 days only |
| Heating Fingerprint Fit | How straight the line is (R², %) |
| Heating Baseline / Balance Point | Where the line crosses zero: the outdoor temperature at which the house stops needing heat |
| Heating Minutes / Degree Days / Expected Minutes / Deviation Yesterday | Yesterday against the line |
| Unusual Heating Days | Days in the last 30 far off the line (door left open, furnace struggling, heat off) |
| Warm-up Last Predicted / Actual / Error | The most recent measured morning heat-up |
| Expected Indoor Peak | How warm the house should get on its own today, from the forecast (tomorrow's in attributes) |
| Indoor Peak Yesterday / Predicted | Yesterday's indoor peak and what the model predicted |
| Warm-up Prediction Bias / Error | Mean signed and absolute error over the last 14 heat-ups, with a verdict (`on_track`, `runs_late`, `runs_early`) |

The daily record (`daily_<entry>.json`) and the heat-up log (`recoveries_<entry>.json`) are kept for years, independent of the 400-day segment store. The dashboard's *Diagnostics* view plots them (the two charts need [apexcharts-card](https://github.com/RomRider/apexcharts-card)).

## 🧊 Smart cooling (summer)

`sensor.intelligent_hvac_cooling_strategy` explains each decision in plain terms:

| Strategy | Meaning |
|---|---|
| `open_windows` | Outdoor air is favourable; open up and back off the AC |
| `coast_no_cooling` | Let the house drift naturally |
| `anticipate_warming` | Cool now, hot later — hold comfort to stay ahead |
| `night_setback` | Cooling is easy; relax overnight |
| `comfort_hold` | Hold the normal target |
| `recover_comfort` | House drifted warm; bring it back |
| `start_precool` / `precool_now` | Start early so cooling doesn't fall behind |

The logic lives in the integration, so the automation stays trivial (included in the comfort package):

```yaml
alias: Intelligent HVAC Smart Cooling
triggers:
  - trigger: homeassistant
    event: start
  - trigger: time_pattern
    minutes: /15
conditions:
  - condition: state
    entity_id: climate.thermostat
    state: [cool, heat_cool]
actions:
  - action: intelligent_hvac.apply_smart_cooling_setpoint
    data:
      climate_entity: climate.thermostat
```

Full details: [documentation/SMART_COOLING.md](documentation/SMART_COOLING.md).

## 🔧 Services

| Service | Purpose |
|---|---|
| `intelligent_hvac.apply_smart_cooling_setpoint` | Compute and apply the recommended cooling setpoint (cooling-safe only; never switches HVAC mode) |
| `intelligent_hvac.force_update` | Re-fetch history and relearn now |

## 🔬 How it works

History → uniform resampling → thermal segments → physics model (heat loss + heating power), backtested → sensors.
Read [documentation/ARCHITECTURE.md](documentation/ARCHITECTURE.md) for the layered design, segment definitions and confidence scoring.

## ⏰ Smart start (winter mornings)

During the day the start time is planned for the coming night from the forecast low and tonight's setback, so it stays put instead of following the daytime temperature. Once the setback starts, the comfort package re-plans every 5 minutes from the real house:

1. **Predict the indoor temperature at heat-up time.** The house coasts toward the outdoor temperature but never below the thermostat's live setpoint, so a 60°F setback plans differently from a 64°F one.
2. **Use tonight's real heat loss.** A one-hour trend sensor (`sensor.intelligent_hvac_indoor_trend`) measures how fast the house is cooling right now; the plan uses whichever is larger, that or the learned coefficient.
3. **Solve the heat-up time** with the physics model (heating power vs. heat loss), iterated so the start time and the predicted start temperature agree.
4. **Commit 15 minutes before the start.** After that the time is fixed and the morning automation fires on schedule.
5. **Never skip a morning.** If a colder-than-expected night means the start is already due, it heats immediately; a fallback automation backs it up if Home Assistant was down at the start minute.

Wake-up time, target, buffer and the maximum lead are all on the dashboard's Settings view.

## ☀️ Warm days

Some days the sun and mild air carry the house well past the target by afternoon (on a 68°F day this house reaches ~76°F with the furnace off). Heating to the full target at dawn is then partly wasted, so with **Ease Off on Warm Days** on:

1. **It learns how warm the house gets on its own:** each day's indoor peak against the outdoor high, over the last 60 days so it follows the season's sun angle (`sensor.intelligent_hvac_expected_indoor_peak`, ± its typical error).
2. **On a warm, sunny forecast the morning target is lowered** by half the predicted overshoot, less the model's error, capped by *Warm-day Max Ease-off* and never below tonight's setback (`sensor.intelligent_hvac_morning_target`). Cloudy or rainy forecasts never ease off. The smart start, fallback and heat-up measurement all use this target.
3. **It keeps checking through the morning** and tops up to the full target if the forecast changes, if the house can't hold the lower setpoint, or if it still isn't warming by the check time (wake-up + *Warm-day Check After Wake*, never before sunrise + 3 h, so it follows the sun across seasons and daylight-saving changes).

Yesterday's actual and predicted peaks are sensors too, so you can watch the prediction earn its keep.

## 🌙 Night setback

For a gas furnace, a cooler house always loses less heat, so a deeper setback always saves energy. The real limits are comfort, and how long the morning heat-up is allowed to take. So the setback is calculated each night instead of picked from fixed tiers:

1. **You set when and how low.** *Setback Starts* (e.g. 22:00; earlier saves more, because the house coasts longer) and *Night Setback Minimum*, the coolest you want the house. On mild nights the house drifts toward it, often never reaching it, and the furnace stays off until morning.
2. **Cold nights get a shallower setback.** From the forecast overnight low and the learned model, it finds the lowest temperature the furnace can recover from within *Longest Morning Heat-up* (default 90 min):

   `heat-up minutes = 60/k · ln((P − k·(setback − outdoor)) / (P − k·(target − outdoor)))`, solved for the setback.

   *k* is the learned heat-loss rate; *P* is the learned heating power.
3. **It stays on the safe side.** The time budget is reduced by the model's backtest error. Heating power is derated when the low is colder than anything the model has seen, and the derating relaxes as cold-weather data comes in.
4. **Every morning teaches it.** *Smart Recovery: Measure Heat-up* times each heat-up against the prediction. `sensor.intelligent_hvac_recovery_speed_factor` keeps a running actual/predicted ratio and scales both the start time and the setback.
5. **Every night teaches it too.** Forecasts are for the airport, not your yard. `sensor.intelligent_hvac_overnight_low_bias` compares the forecast low the plan used with the coldest reading actually seen, and learns how far off the forecast runs for *your* house. It moves slowly on purpose: each night counts 20%, and it's shrunk toward zero until several nights agree, so one surprise night only nudges it.
6. **It follows the night as it unfolds.** If the plan turns colder after the setback has started, the setpoint is raised to match, but only while it's still the setback the plan set, so a temperature you set by hand is never touched.

None of this is tuned to one house. Thick walls, a big furnace, or a drafty old place each learn their own heat loss, heating power, recovery speed and forecast error, starting conservative and converging over the first weeks.

### What it saves, and what it doesn't

The goal is honest savings, in line with the U.S. DOE's guidance (roughly up to 10% a year from a 7–10°F setback for 8 hours):

- **Savings come only from the hours the house is actually cooler.** Heat leaks out in proportion to how much warmer it is inside than outside, so a cooler house leaks less. That's the whole saving.
- **Much of the "furnace off all night" is paid back in the morning.** Walls, floors and furniture give up heat overnight, and the furnace puts it back after wake-up. Expect real but modest savings, not "no heating all night = 8 hours saved".
- **Holding the night warmer never saves more** with a gas furnace. A warmer house loses heat faster all night. (Heat pumps with electric backup are the exception; see the note below.)
- **Measured, not claimed:** `sensor.intelligent_hvac_setback_savings` estimates each night's savings from your own *heating fingerprint* × the °F-hours spent below target. Its attributes include a running average in minutes and as a share of a day's heating.

### The trade: a warmer morning

After the house reaches the target, the furnace keeps running longer cycles for a couple of hours while the walls and furniture warm back up. You'll notice warm forced air through the morning. If you work from home, that's a cozy morning, not a malfunction.

Tonight's setback, the forecast low it used and the expected heat-up are on the dashboard (Settings → Setback). Details: [packages/README.md](packages/README.md#night-setback-as-deep-as-the-furnace-can-recover-from).

> Heat pump? A long recovery can bring on electric backup heat. Keep *Longest Morning Heat-up* short or the minimum higher.

## 🗺️ Roadmap

The heating model runs on physics (heat loss + heating power), is backtested against real recoveries, and is corrected by every measured morning. A fixed-lead **fallback heat-up** stays in place as a safety net. Details and status: [documentation/ROADMAP.md](documentation/ROADMAP.md).

Feedback and issues very welcome: <https://github.com/JHenzi/IntelligentHVAC/issues>

## 🤝 Contributing

See [documentation/DEVELOPMENT.md](documentation/DEVELOPMENT.md).

## 📄 License

[GPL-3.0](LICENSE)

---

<p align="center"><i>Made by a human, with AI, so machines serve human needs.</i></p>
