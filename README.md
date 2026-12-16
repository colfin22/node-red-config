<div align="center">

# 🔴 Node-RED — Smart Home Flows

[![Node-RED](https://img.shields.io/badge/Node--RED-flows-8F0000?logo=nodered&logoColor=white)](https://nodered.org/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-companion-41BDF5?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![Flows](https://img.shields.io/badge/Flows-12-success?logo=nodered&logoColor=white)](data/flows.json)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Repo](https://img.shields.io/badge/Repo-Public-brightgreen)](https://github.com/colfin22/node-red-config)

*The automation brain behind a family smart home in Ireland.*

<a href="https://www.buymeacoffee.com/colfin22"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="40"></a>

</div>

---

The Node-RED flows + config behind the automations in [colfin22/ha-config](https://github.com/colfin22/ha-config). Home Assistant handles the simple, single-trigger stuff; the multi-input, **stateful** logic lives here — deciding the house's mode, arming the alarm, making heating calls from presence + forecast + tariff, and turning camera detections into one smart notification. Runs in Docker alongside Home Assistant; this repo adds flow versioning and quick recovery.

**Twelve flows**, one Node-RED tab each:

| Tab | What it does |
|---|---|
| [House Mode](#house-mode--how-it-works) | Decides Home / Away / Sleeping |
| [House Alarm](#house--shed-alarm--how-it-works) | Arms and disarms the house from House Mode, alarm alerts, phone battery watch |
| [Alarm NFC Tags](#shed--nfc-tags-tab-alarm-nfc-tags) | Door tags disarm the house or shed, shed re-arm |
| [Camera Concierge](#camera-concierge--how-it-works) | Frigate detections into grouped phone alerts, couriers, car deterrent |
| [Heating Control](#heating-control--how-it-works) | Thermostat and hot-water diverter from House Mode, schedule and forecast |
| [Infra Watchdog](#infra-watchdog--how-it-works) | Escalating alerts from Uptime Kuma |
| [Infra Health & Alerts](#infra-health--alerts--how-it-works) | Server, storage and backup alerts |
| [Paperless](#paperless--how-it-works) | Push for emailed documents |
| [Person Config](#household-config-dashboard--who-gets-what-without-editing-a-flow) | The Household dashboard page: recipients and settings |
| [Doorbell Webhook](#doorbell-webhook--how-it-works) | Button press to phone push |
| [HA notifications](#ha-notifications--how-it-works) | Home Assistant automations send their pushes through here |
| [Assist History](#assist-history--how-it-works) | Answers "who was at the door?" for the voice assistant |

## Start here if you only want one flow

Most visitors want a single flow, not this whole setup. Nothing below assumes you run anything the
way I do.

1. **Grab the tab you want** from the [`flows/`](flows/) directory. Each file is an importable
   JSON for one tab, regenerated automatically on every nightly backup.
2. **Import it** into your own Node-RED via **Menu → Import**. Each file already includes the
   config nodes its flow references (a Home Assistant server node, and the MQTT broker for the
   camera flow). They are exported without secrets, along with any
   [shared subflows](#shared-subflows) the tab uses. When you import a second tab, Node-RED will say
   those already exist: keep the one you have.
3. **Point the config nodes at your own setup.** Double-click any Home Assistant node, edit the
   server, and fill in your Base URL (with the scheme and port, e.g. `http://192.168.1.10:8123`)
   and a Long-Lived Access Token. Same for the MQTT broker on the camera flow.
4. **Set the environment variables the flow needs** (next section).
5. **Replace the entity ids that are still mine** (the table after that).

## Configuration lives in environment variables

Anything specific to a household — who lives there, which phones to notify, which server to poll —
is read from environment variables rather than written into the flows. Copy
[`.env.example`](.env.example), which documents every variable, and fill in your own values.

**Setting them when you imported a single tab:** there is no `docker-compose.yml` in play, so `.env`
does not apply. Set them in the editor instead: double-click the flow tab's name, then the
**Environment Variables** tab. That needs Node-RED 2.1 or newer.

| Variable | Used by |
|---|---|
| `NABU_URL` | Camera Concierge — base URL for snapshot, GIF and clip links (see its Prerequisites) |
| `MQTT_HOST` | The MQTT broker config node (Camera Concierge) |
| `KUMA_STATUS_URL`, `KUMA_HEARTBEAT_URL` | Infra Watchdog — Uptime Kuma status page, used to name monitors and to clear stale outages |
| `PVE_API_TOKEN`, `PVE_API_BASE`, `PVE_NODES` | Infra Health & Alerts — the morning Proxmox backup check |
| `PERSON_n_NAME`, `PERSON_n_HA_USER_ID` | People (below) |
| `ASSIST_HISTORY_TOKEN` | Assist History — the shared token a request must carry |

**People** are set up on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow),
not in the environment. Only two per-person variables are still read, in numbered slots 1 to 8
(empty slots are skipped):

| Variable | Example | Meaning |
|---|---|---|
| `PERSON_1_NAME` | `Alice` | First name. The alarm says "Alice's bedroom window" rather than "the alice bedroom window", and the NFC tag and heating status name who did it |
| `PERSON_1_HA_USER_ID` | `da119…` | Their Home Assistant user id. Attributes "who changed the heating" and who scanned an NFC tag |

`PERSON_n_ENTITY`, `PERSON_n_PING`, `PERSON_n_NOTIFY`, `PERSON_n_ROLE`, `PERSON_n_ONLY_WHEN_HOME`
and `PERSON_n_BATTERY` are **no longer read anywhere**. A fresh install with no dashboard settings
shows nobody as a resident, which degrades loudly (nothing arms or sleeps) rather than silently.

## Household Config dashboard — who gets what, without editing a flow

This is the `Person Config` tab. A **Node-RED Dashboard 2.0** page (`@flowfuse/node-red-dashboard`, install with `npm install
@flowfuse/node-red-dashboard` inside the container) at **`/dashboard/household`** lists every HA
`person.*` entity — fetched live, so a person added in HA just appears on next refresh with safe
defaults (House Mode role `none`, every toggle off) rather than needing a flow edit. Per person:

- **House Mode role** — `none` / `guest` / `resident` (feeds the House Mode tab's residents/guests
  list directly). Presence for whoever has a role is watched via a whole-house `state_changed`
  event filter, not a fixed entity list — so promoting a person on the page gets them real-time
  Home/Away/Sleeping reactions immediately, no flow edit.
- **Security** — alarm arm/disarm/trigger/failed-to-arm pushes, phone-battery pushes and the shed-left-open alert.
- **Only when home** — only push Security notifications to this person while they're physically
  present (the old `PERSON_n_ONLY_WHEN_HOME`, now per-person and independent of role).
- **Camera / Doorbell** — Camera Concierge pushes.
- **House-mode-change** — the mode-change push itself.
- **Heating changes** / **Freeze warning** — the two heating notification types.
- **Infra alerts** — Infra Watchdog + Infra Health & Alerts phone pushes, and (dynamically, for
  whoever currently has it on and is home) the Infra Watchdog TTS announcement.
- **Time zone**: read only, from the companion app's "Current time zone" sensor on the person's
  linked phone (switch that sensor on in the app). Keeps the last known zone if the phone goes
  offline, and shows "not reporting" if it has never sent one.
- **Quiet hours per person**: infra alerts, low battery alerts and the freezing morning push wait
  until that person's quiet hours end, at their own local time, then arrive with "(triggered HH:MM)"
  in that local time. Heating change pushes are skipped for anyone in their quiet hours, as before.
  Held messages use the `file` context store, so a restart keeps them. Each send, hold and release is
  logged to `data/quiet_send.log`. House Mode, heating schedules, rates and speaker announcements
  stay on the house clock. Security and camera pushes still arrive at any hour.
- **Home reminders**: off by default. Home Assistant automations for household reminders go to whoever has this on, even when out, held in their quiet hours. See the HA notifications tab.
- **Forecast**: stored per person, off by default. No flow reads it yet.
- **Battery sensor** — free-text entity id (e.g. `sensor.xxx_battery_level`); low-battery
  monitoring only runs for **Resident**s with this set (the old `PERSON_n_BATTERY`, now per-person
  and dashboard-editable). Notified to whoever currently has Security on.

A toggle with no resolvable notify target (no linked `device_tracker`/`notify` entity) renders
disabled with a reason, rather than silently doing nothing. Backing store is
`data/person_config.json` (entity ids, booleans and each last known time zone, no secrets; not in this repo — `data/*` is
gitignored, so it is not in the git backup), loaded
into `global` context on deploy/tick so every consumer flow reads it live — no redeploy needed
after a toggle change. Every consumer that reads it (House Mode, House Alarm, Camera Concierge,
Heating Control, both infra flows, battery monitoring) builds its notify/watch list dynamically
from whoever currently has that channel/role on, so it scales to any number of people without a
flow edit.

A second section, **Climate**, holds the Heating Control preset temperatures (night / comfort /
hot / eco / frost). Each box takes 5–30°C in 0.5° steps (the thermostat's own limits) and saves on
blur/Enter to `data/heating_config.json`, loaded into `global.heating_config`. The heating
controller reads it on every 60 s tick, so a change reaches the thermostat within a minute. An
invalid entry is refused and the box snaps back to the stored value; a missing file or a bad value
falls back to the defaults built into the controller. `heating_config.json` is not in the git backup.

A third section, **Security**, holds the alarm timings, saved the same way to
`data/security_config.json` (`global.security_config`, also not in the git backup) and read live
by the alarm flows, each falling back to its built-in default:

| Setting | Default | Used by |
|---|---|---|
| Shed stays disarmed after a back-door tag scan, at most | 2 h | Alarm NFC Tags (applies from the next scan) |
| Shed re-arms once its door has been closed for | 15 min | Alarm NFC Tags |
| Nightly shed re-arm | 22:00 | Alarm NFC Tags (a 60 s tick fires once a day in the 5 min after this time) |
| Night-arm retry, after the door/window that blocked `arm_night` is closed | 20 min | House Alarm (one retry) |
| Phone low-battery alert level | 15 % | House Alarm battery monitoring |
| Battery alerts quiet from / until | 22:00 / 07:00 | House Alarm: low-battery pushes are recorded for one summary while everyone on the Security list is inside this window at their own local time. It is sent when the first person's window ends, and anyone still asleep gets it when theirs ends |

A fourth section, **House Mode**, holds the House Mode engine's timings (`data/house_mode_config.json`
→ `global.house_mode_config`, not in the git backup). `hm-engine` reads them on every message, so a
change applies within its 2-minute tick; an Away countdown already running keeps its delay.

| Setting | Default |
|---|---|
| Everyone out for this long → Away (also the re-check delay while indoor motion holds it off) | 20 min |
| Indoor motion within this long holds off Away | 15 min |
| Quiet for this long → Sleeping | 20 min |
| Sleeping can start between | 22:00 – 07:00 |
| Activity wakes the house between | 06:00 – 23:00 |
| After waking, no Sleeping for | 2 h |
| A hand-set house mode holds for | 4 h |
| Maintenance mode switches itself off after | 4 h |

The two windows are checked together, to protect the night alarm: the Sleeping window must cross
midnight, the wake window must be same-day, and the wake window may start at most 1 h before the
Sleeping window ends and finish at most 1 h after it starts. A wake window that ran on into the night
once let late-evening motion wake the house and disarm the night alarm. An edit that breaks a rule is
refused, and a stored pair that breaks one falls back to the defaults.

A fifth section, **Cameras**, holds four Camera Concierge timings, the car-deterrent switch and its end time (`data/camera_config.json` →
`global.camera_config`, not in the git backup), read on every detection:

| Setting | Default |
|---|---|
| Same kind in the same zone within this time → one push (incident window) | 2 min |
| Repeat-push gap for detections outside the zone groups (same label) | 60 s |
| Front door opened within this time → doorbell popups and pushes skipped (one value shared by `cam-door-fn` and `cam-fd-gate`) | 60 s |
| Car deterrent on/off (a switch; when off, a person at the car while Sleeping is only logged) | on |
| Car deterrent cooldown (minimum 1 min, so it always outlasts the ~30 s strobe) | 2 min |
| Car deterrent ends at (05:00–12:00; it can fire again from the start of the Sleeping window) | 08:30 |

A sixth section, **Infra**, holds the Infra Watchdog escalation timings (`data/infra_config.json` →
`global.infra_config`, not in the git backup), read on every Uptime Kuma event. An outage already
running keeps the timers it started with; after a Node-RED restart the resume logic uses the current values.

| Setting | Default |
|---|---|
| A monitor must stay down this long before the first push | 90 s |
| Escalate to push + speaker announcement after | 10 min |
| Repeat reminder: core monitors, or a big outage | 15 min |
| Repeat reminder: other monitors | 60 min |
| This many down at once counts as a big outage | 3 |
| Infra alerts quiet from / until — **both** infra flows (applied at each person's local time. `iw-engine` stays silent only while everyone on the infra list is inside it, then sends the overnight summary. `sf-dispatch-notify` holds messages for anyone still inside it) | 22:00 / 07:00 |

The grace must be shorter than the escalation and the core repeat no longer than the other; an edit
that breaks either is refused (as is a quiet start equal to the end), and a stored set that breaks one falls back to the defaults.

A seventh section, **Infra Health**, holds the Infra Health & Alerts thresholds (`data/health_config.json` →
`global.health_config`, not in the git backup). The rule table in `ih-engine` keeps the defaults; the settings
override them per group on every sensor update, so a new threshold takes effect at the sensor's next change.

| Setting | Default | Rules |
|---|---|---|
| CPU high above | 85 % | Proxmox nodes, Nextcloud + Docker VMs |
| Must stay high for | 5 min | CPU, TrueNAS disk temperature, Frigate disk |
| Memory high above | 85 % | Proxmox nodes, Nextcloud + Docker VMs |
| Disk high above | 85 % | Proxmox nodes, Nextcloud + Docker VMs |
| PBS remote storage above | 80 % | PBS remote VPN datastore |
| TrueNAS disk temperature above | 45 °C | sda–sde |
| Frigate recording disk above | 85 % | Frigate CCTV disk |
| Frigate / a camera offline for | 2 min | Frigate LXC + the five cameras |
| Nextcloud storage free below | 500 GB | Nextcloud free space |

An eighth section, **Heating**, holds the Heating Control schedule (`data/heating_schedule.json` →
`global.heating_schedule`, not in the git backup). `heat-fn` reads it every 60 s tick and `heat-fc-fn`
at the forecast check, so both anchor to the same wake times. A boost already running keeps its end time.

| Setting | Default | Rule |
|---|---|---|
| Wake time, weekdays / weekends (outside summer) | 06:30 / 07:30 | 04:00–11:30 (Sleeping-mode comfort ends at noon) |
| Wake time in summer, every day | 07:00 | as above |
| Summer starts on the 1st of / ends at the end of (month dropdowns; stored as 1–12) | June / August | start month ≤ end month |
| Evening "hot" window (Home) | 19:00 – 22:00 | start before end |
| Boost lasts | 2 h | 0.5–6 h (the HA card button still reads "Boost 2 h") |
| Pre-heat earlier when the forecast low is under 8 / 4 / 0 / −3 °C | 15 / 30 / 45 / 60 min | colder never gets less |
| Forecast check time | 21:30 | 18:00–23:55; a 60 s tick runs it once a day in the 5 min after this time |
| Heading-home pre-heat starts within / stops beyond | 10 / 12 km | stop beyond start |
| Away this long → frost (Away 24h+ toggle on; also stops the Eddi) | 24 h | 1–168 h |

An edit that breaks a rule is refused; a stored group that breaks one falls back to that group's defaults.

A ninth section, **Weather alerts**, holds one time shared by the HA fog and frost warnings
(`automation.fog_warning_commute`, `automation.frost_warning_car_windscreen`, weekdays only). Unlike the
other sections it is not a JSON file: the value lives in the HA helper `input_datetime.weather_alert_time`,
which both automations use as their time trigger. The page reads the helper on load and every 120 s and
writes it with `input_datetime.set_datetime`, so a change made in HA directly shows up within 2 minutes.
The helper has no `initial`, so its value survives an HA restart.

| Setting | Default | Rule |
|---|---|---|
| Fog and frost alerts, weekdays at | 07:30 | 05:00–09:00; anything else is refused and the box snaps back |

### What to search and replace

Every id below is mine and will not exist on your system. Nothing errors when a name does not
match, the branch just silently never fires, so work through the list rather than waiting for
an error to tell you.

| What | Mine | Where |
|---|---|---|
| Camera names | `Doorbell`, `Front_Car`, `Front_Van`, `Rear_Door`, `Rear_Shed` | Camera Concierge. **Must match your Frigate config exactly, capitals and all** |
| House mode | `input_select.house_mode` | Every flow. This is the orchestrator, it drives most of the logic |
| Maintenance switch | `input_boolean.maintenance_mode` | Both infra flows — suppresses alerts during planned work |
| Patio door switch | `input_boolean.patio_door_open` | Camera Concierge (silences the rear cameras) |
| Front door contact | `binary_sensor.front_door_contact` | Camera Concierge (silences the doorbell popup and the doorbell pushes on the way out) |
| Speakers and displays | `media_player.kitchen_display_cast`, `media_player.sitting_room_speaker_cast`, `notify.nvidia_shield` | Camera Concierge TTS, alarm voice |
| Bedroom speaker | `media_player.*_bedroom_speaker_cast` | Person-at-the-car deterrent |
| Lights | `light.hallway`, `light.sitting_room`, and the per-room lights in the House Mode activity watcher | Camera Concierge deterrent, alarm strobe, House Mode activity |
| Motion and presence | `binary_sensor.hallway_motion_sensor_occupancy` and the other three indoor sensors | House Mode — these are what "activity" means |
| Road zones | `Front_Road_Zone1`, `Front_Road_Zone2` (Frigate zones) | Camera Concierge courier and bin lorry TTS |
| Bin calendar | `calendar.panda_waste` | Camera Concierge bin lorry TTS (only on a collection day) |
| TVs | `binary_sensor.lg_tv_online`, `binary_sensor.samsung_tv_online` | House Mode quiet detection |
| Weather warnings | `sensor.met_eireann_warning_level` | House Mode storm overlay (Irish-specific) |
| Infrastructure sensors | the `sensor.node_proxmox_*`, `sensor.node_proxmox2_*`, `sensor.truenas_*`, `sensor.nextcloud_*` and `sensor.docker_*` families, plus the five `camera.*` entities | Infra Health & Alerts rule engine (the watcher node's entity list and the rule table in `ih-engine`) |
| NFC tag ids | `HOUSE_TAG`, `SHED_TAG` and `SHED_TAG2` at the top of `nfc-fn` | Alarm NFC Tags. Scan your tag once and copy its id from the HA `tag_scanned` event |
| Shed door contact | `binary_sensor.shed_door_contact` | Alarm NFC Tags |
| Thermostat | `climate.netatmo_smart_thermostat` | Heating Control |
| Heating dashboard helpers | `input_button.heating_boost_start` / `_cancel`, `input_number.heating_boost_temperature`, `input_boolean.heating_extended_away`, `input_text.heating_status` / `_status_by` | Heating Control |
| Proximity sensors | `sensor.<home>_nearest_distance`, `sensor.<home>_nearest_direction_of_travel` (from HA's Proximity integration) | Heating Control heading-home pre-heat |
| Weather | `weather.forecast_home` | Heating Control forecast pre-heat |
| Hot-water diverter | `select.myenergi_eddi_<serial>_operating_mode` | Heating Control (stopped while the house is empty 24 h+) |
| Doorbell face and postman sensors | `sensor.doorbell_last_recognized_face`, `sensor.frigate_postman_last_camera` | Camera Concierge |
| Announcement and strobe scripts | `script.tts_announce`, `script.strobe_lights` | Every announcement; the car deterrent strobe |
| HA address for the snapshot copy | the address inside `cam-cast-download` and `cam-cast-wipe` | Camera Concierge kitchen-display popup |
| Status helpers | `input_text.house_mode_reason`, `input_text.alarm_status_by`, `input_boolean.guest_mode` | House Mode, Alarm, Heating |
| Doorbell push | `camera.doorbell`, the `/house-security/doorbell` dashboard view, `FALLBACK` in `dbw-fn`, the provider id and prompt in `dbw-ai` | Doorbell Webhook |
| Door, window and camera lists | `door_ids` and `CAMS` in `ah-auth` | Assist History |

---

# House Mode — how it works

![The House Mode flow in the Node-RED editor](docs/house-mode.png)

The **House Mode** tab (`tab-hm`) is the household state orchestrator. It computes and maintains `input_select.house_mode` — the single source of truth that other flows (alarm, heating and infrastructure alerts) consume so each doesn't have to do its own presence tracking.

The timings in this section (the 20-minute Away timer, 15-minute motion look-back, 20-minute quiet period, 22:00–07:00 Sleeping window, 06:00 wake time, 2-hour re-entry block and 4-hour maintenance expiry) are the defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **House Mode** section.

## Three states + overlays

- **Home** — at least one resident is in (or just arrived).
- **Away** — all residents out, confirmed by a 20-minute quiet period (see below).
- **Sleeping** — everyone in bed; auto-detected overnight.
- **Overlays** (independent of the above): `storm_mode` (auto from Met Éireann warnings), `maintenance_mode` (blocks Away, silences all infra alerting while planned maintenance is under way, auto-expires after 4 hours). `guest_mode` blocks Away (someone is in who has no tracked phone), the same rule the alarm and heating already follow.

## Away detection
All residents out → 20-minute timer → `Away`. At the fire point the engine checks the indoor sensors (sitting-room mmWave, office, landing, hallway) for motion in the last 15 minutes — if anyone is still moving around, it holds off and retries every 20 minutes. `maintenance_mode` and `guest_mode` also block the transition. Anyone arriving during the countdown cancels it immediately.

Turning `maintenance_mode` on while the house is Away puts it straight back to Home.

## Sleeping detection (auto, 22:00–07:00)
Requires: mode is `Home`, a resident is home, `maintenance_mode` off, both TVs off, no indoor sensor on, the sitting-room light off, and no activity for 20 minutes — where activity means any of the 25 tracked lights, either TV, any dimmer press, or any indoor sensor. A 2-hour re-entry block prevents flipping back to Sleeping straight after waking. Activity wakes the house (back to Home) only between 06:00 and 23:00, so a late-evening trip to the kitchen can't disarm the night alarm.

## Changing the mode by hand
Picking a mode yourself holds it for 4 hours; the engine leaves it alone until then. The change is published as `changed by hand` (see below).

## People config (`hm-cfg` node)
Roles come from the Household Config dashboard (`global.person_config`), re-read on every tick. **Residents** enable Sleeping and trigger Away. **Guests** only count towards "anyone home" — they prevent Away when physically present but don't enable Sleeping. Presence is the person entity, OR'd with an optional second "phone on Wi-Fi" sensor set per person on the dashboard. Anyone in the house with no tracked phone is excluded from both, and the indoor sensors are their safety net.

### Implementation notes
- All Away evaluations use a fresh live HA snapshot via `ha-get-entities` — no stale flow context.
- `server-state-changed` nodes always use `outputInitially: false`; startup state is seeded via an inject → `ha-get-entities` → function chain (global context is not populated reliably at 1 s after start).
- On every state change: sets `input_select.house_mode` via `hm-set-mode`, logs to `/data/house_mode.log` with a local timestamp + reason, pushes a notification to everyone with **House-mode-change** on, and publishes the **same reason** to `input_text.house_mode_reason` (`hm-reason`).
- **Why the reason is published, not just notified:** the engine always knew *why* it changed mode — `morning activity (light.sitting_room)`, `resident returned`, `all residents left (20m)`, `quiet 20m, no activity` — but that string only ever reached a push notification. Other flows (the heating controller, below) can now name the actual cause instead of guessing at it. A **manual** mode change publishes `changed by hand`, so a consumer can't attribute it to whatever the engine last decided.
- **Self-heals a corrupted `input_select.house_mode` entity (23-09-2026).** An HA Core restart can fail to restore this helper's real prior state and fall back to its configured default instead — this happened at 02:42 one night and left the entity reading `Home` for hours while the house was actually still asleep, which fed a wrong "morning boost" into the heating controller and a stale reading into Camera Concierge. The engine's own in-memory `flow.mode` survives an HA-only restart (Node-RED itself didn't restart), so on every 2-minute tick it compares the live entity against its own remembered mode and **writes the entity back** if they've drifted, logging `[house-mode] RECONCILE: entity=X internal=Y`. A non-tick state seed also now prefers its own remembered mode over the raw entity, so a single bad snapshot can't poison it going forward either.

---

# House & Shed Alarm — how it works

![The House Alarm flow in the Node-RED editor](docs/house-alarm.png)

Two tabs automate the **Alarmo** alarm — `alarm_control_panel.house` and `.shed` (two independent panels); none needs a code. The **house** alarm is driven by House Mode state; the **shed** is NFC-driven. All notifications and voice announcements are **state-driven**, so they fire however the alarm changes — phone, Alarmo card, NFC, or automatic.

> Node-RED signs in to Home Assistant as its own dedicated **"Node-RED" user**, so Alarmo's activity log attributes automatic arm/disarm to *Node-RED* instead of a person. Manual arm/disarm still shows whoever did it.

## House — auto arm/disarm via House Mode (tab `House Alarm`)
The alarm follows `input_select.house_mode` directly:

- **Away** → `alarm_arm_away` (house)
- **Sleeping** → `alarm_arm_night` (house) — silent, no announcement; people are in bed
- **Home** → `alarm_disarm` (house). The disarm is announced straight away (*"House alarm disarmed."*); nothing is said when Home comes from Sleeping. A door-gated *"Welcome home, [name]"* line still exists in the flow (`aa-welcome-fn`) but is disabled and unwired.

All presence tracking and timing live in the **House Mode** tab — the alarm tab just reacts to the resulting state. On Node-RED restart, a startup inject reads the current `house_mode` and `guest_mode` via `ha-get-entities` and syncs both into flow context before the first evaluation.

Two robustness details: a **60-second reconcile** compares the live `house_mode` against the last mode the flow processed and re-applies any change missed during a websocket drop (a manual disarm is respected — it only reacts to *missed mode changes*, never to alarm state). And every arm/disarm call is **idempotent** — if the panel is already in the target state the call is skipped, so nothing spams the Alarmo log with "cannot go to state X from X".

## Guest mode
When `input_boolean.guest_mode` is on, only **Away** arming is suspended (guests moving around would trip an away-armed alarm):
- House mode going **Away** → alarm stays as-is (arm away skipped silently)
- House mode going **Sleeping** → **still arms night** — guest mode does NOT block night arming (changed 02-07-2026), so the perimeter stays armed overnight with guests in
- **Home always disarms** regardless of guest mode

When guest mode is turned **off**, the flow immediately re-evaluates the current house mode and arms accordingly — if the house is already Away it arms away, if Sleeping it arms night, if Home it does nothing.

## Alarm notifications + voice (same tab)
Derived from the state of `.house` + `.shed` (Alarmo's own events are internal, not on the HA bus). Five events → **a push to everyone with Security on** (on the dashboard) **+ a spoken announcement** on the home audio group: **armed · disarmed · triggered · no-longer-triggered · failed-to-arm.** Trigger/failure messages carry the cause (open sensors); a failure is recognised both as an instant refusal and as an exit-delay arm that aborts back to disarmed with sensors open (a cancelled exit delay with nothing open stays a plain disarm). Anyone with **Only when home** set is only pushed while at home. Arming for the night and disarming from night are pushed but not spoken, because people are in bed. Pushes go through the shared dispatch subflow with the Security flag, the same as every other tab.

## Night-arm retry
Alarmo refuses `arm_night` while a door or window is open, and the house would then sit unarmed all night. If that happens, the flow waits until every blocking sensor is closed again, gives it 20 minutes for whoever shut it to settle back down, and tries once more. The "failed to arm" line is spoken only once a night.

## Phone battery watch
Every 5 minutes the flow checks the phone battery sensor of each **Resident** who has one set on the dashboard. Crossing below 15 % pushes "Phone battery low" to everyone with Security on (a dead phone breaks presence, and with it auto-disarm); climbing back above it while charging pushes a recovery. Inside the quiet hours (22:00–07:00 by default) these are held and sent as one summary at the end. The level and the hours are on the dashboard → **Security**.

## Ways to disarm the house
1. **House Mode → Home** — automatic on resident arrival (handled by House Mode tab).
2. **Front-door NFC tag** — instant and deterministic.
3. **Manual** — the Alarmo app or panel.
4. **Touchpad** *(planned)* — a physical keypad for the one case software can't cover: a fully-dead phone on arrival.

## Shed + NFC tags (tab `Alarm NFC Tags`)
The 2-hour cap, the 15-minute door-closed delay and the 22:00 nightly time below are the defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Security** section.

- Listens for the HA `tag_scanned` event.
- **Front-door tag** → disarm the house (no-op if already disarmed).
- **Back-door tag** (either of two tag ids) → disarm the shed for up to **2 hours**. It re-arms when **either** the shed door has been **closed for 15 minutes** (after being opened) **or** the **2-hour cap** is reached *with the door closed* (watching `binary_sensor.shed_door_contact`).
- **Shed left open at the 2-hour cap** → it does **not** arm; instead it **notifies everyone + announces** that the shed has been left open and unarmed, then waits to re-arm when the door is finally closed for 15 minutes.
- **Nightly 22:00 auto-arm** → arms the shed only if it is currently disarmed and the door is closed — a catch-all for a shed left disarmed during the day.

## Strobe (HA, not Node-RED)
Two separate HA automations — one on `alarm_control_panel.house`, one on `.shed` — trigger on each panel's `triggered` state and run `script.strobe_lights` on `light.downstairs` until that panel is disarmed. A siren is planned.

### Implementation notes
- `server-state-changed` triggers use an **explicit entity list** — the `substring`/`regex` filter throws `a?.some is not a function` on this palette version.
- All `api-call-service` nodes use the `action` property — the old separate `domain`/`service` fields are deprecated in v1.0 of the palette. **Static calls:** set `action: 'domain.service'`. **Dynamic calls** (action from message): set `action: '{{payload.action}}'` (mustache). Do not use `actionType`/`dataType` — the palette ignores them; the only way `isDynamicValue()` returns true is mustache or a Node-RED env var.
- Notify dispatch uses the `action` form (`{action:'notify.x', data:…}`); both alarm tabs push through the shared `sf-dispatch-notify` subflow (flag `security`), which reads `global.person_config` at send time, so the dashboard is the one source of truth.
- TTS for alarm state changes is centralised in the notification engine (one announce per event, any source); the NFC shed-open alert announces from the NFC tab as it is not an alarm state change.

---

# Heating Control — how it works

The schedule timings below (wake times and summer months, the 19:00–22:00 evening window, the 2-hour boost, the pre-heat lead times and 21:30 forecast check, the 10/12 km heading-home distances and the 24-hour frost delay) are defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Heating** section. The temperatures are in the **Climate** section.

![The Heating Control flow in the Node-RED editor](docs/heating-control.png)

Runs off House Mode + time of day, driving the **local HomeKit** thermostat (`climate.netatmo_smart_thermostat`). The Netatmo holds a flat **eco 19°C** baseline; this flow only ever *raises* above it and re-asserts the target every 30 minutes so a manual override never lapses back to the baseline.

## Temperatures
Set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Climate** section, so they can be changed without editing the flow. Defaults (used when `data/heating_config.json` is missing or a value in it is invalid):

eco 19 · night 19 · comfort 19.5 · hot 20 · frost 12

## Schedule (House Mode + time)
- **Home** → comfort; **hot** between 19:00–22:00
- **Sleeping** → night overnight; comfort from a wake time that varies by season: **06:30 weekdays / 07:30 weekends** (Sep–May), **07:00 every day** in June–August
- **Away** → eco; drops to frost after 24 h empty (gated by the `Away 24h+` dashboard toggle, `input_boolean.heating_extended_away`)
- The same 24 h-empty state also **stops the hot-water solar diverter** (no point heating water for an empty house); it goes back to normal when anyone returns, when a pre-warm boost is started, or when someone is heading home — and the flow only ever writes on those transitions, so a manually-stopped diverter is left alone

## Forecast pre-heat
Nightly at **21:30** it reads the Met Éireann hourly forecast for tomorrow's 05:00–07:00 low and starts that day's warm-up **earlier** — the colder it is, the earlier: 4–8°C → 15 min, 0–4°C → 30 min, −3–0°C → 45 min, below −3°C → 60 min. A phone push the night before, **only when the low is sub-zero**, to everyone with **Freeze warning** on (on the dashboard). Every night the result (low, lead minutes, wake and start times) is also sent to Home Assistant as a `heating_preheat` event, for a sensor or card.

## Wake-up nudge
Whenever the schedule moves from night to comfort (the scheduled wake time, an early wake when the house leaves Sleeping, or a forecast pre-heat start), the target sits **0.5° above comfort for the first 15 minutes** to get the house moving. The status line calls it `morning boost`.

## Proximity pre-heat
When the house is empty and someone is driving home (within 10 km and getting closer, via the Proximity integration), it warms toward comfort so it's ready on arrival. The pre-heat **latches** once triggered — a GPS wobble flipping "towards" to "away from" for a moment can't bounce the setpoint mid-approach; it releases only when they arrive (house leaves Away) or genuinely leave the area again (beyond 12 km).

## Boost
Boost from the **dashboard** (pick a temperature, tap Boost) or by nudging the thermostat **above** the scheduled target — either way it holds for **2 hours** before the schedule resumes, and re-boosting restarts the clock. Turning the thermostat down to or below the schedule (or tapping Cancel on the dashboard) **cancels** the boost — a turn-down is never treated as a "boost" (this also absorbs the Netatmo app's boost-delete, which reverts the device to its 19 baseline). A boost still cancels the moment everyone leaves — but you can start one from the dashboard while the house is Away to pre-warm it before arriving home; it holds the usual 2 hours, so if nobody makes it back it lapses to the Away setback.

## Heating notifications
A real change of target pushes a short line (e.g. `Home -> comfort 19.5C`, `Boost 22C, holding until 15:30`) to everyone with **Heating changes** on. Anyone inside their own quiet hours (22:00–07:00 at their local time) is skipped; the status line below still updates.

## "Why did the heating change?"
The controller writes a short status to `input_text.heating_status` — used both by the heating card and by a **Recent activity** logbook card — as `preset temperature — reason (auto or manual)`, and it names **what is driving the number**:

| Status line | Meaning |
|---|---|
| `comfort 20° — morning boost (auto)` | the 15-minute wake-up nudge |
| `comfort 19.5° — morning (auto)` | the morning schedule |
| `hot 20° — evening (auto)` | the evening window |
| `night 19° — sleep (auto)` | overnight |
| `eco 19° — nobody home (auto)` | everyone is out |
| `frost 12° — empty over 24h (auto)` | long absence |
| `comfort 19.5° — cold morning (auto)` | forecast pre-heat |
| `comfort 19.5° — heading home (auto)` | proximity pre-heat |
| `boost 22° — until 15:30 (manual)` | dashboard or thermostat dial |

`manual` means a boost, or a house mode that was changed by hand. `input_text.heating_status_by` says who: the person who pressed the dashboard button, `hand` for the dial, otherwise `Node-RED`.

## If the thermostat does not answer
While the thermostat is `unavailable` nothing is counted as sent, so the target is written on the first tick after it returns. A write that fails is retried every minute, five times, and then reported through the tab's error alert. A newer target cancels a pending retry.

## Guest mode
While `input_boolean.guest_mode` is on the heating never drops to the Away setback (visitors stay warm); the normal overnight and morning behaviour still applies.

### Implementation notes
- Tab `Heating Control`; controller `heat-fn`, fed by `heat-get` — an **`ha-get-entities` version 3** node. **A version-1 node returns an empty list**, which silently broke this flow (it fell back to "Home" and never saw Away) until fixed 02-07-2026. When adding a get-entities node, clone a v3 one.
- Triggers: `input_select.house_mode` change + a **60 s heartbeat**; output de-duped with a **30-min re-assert**.
- Forecast sub-flow: `heat-fc-cron` (a 60 s tick) → `heat-fc-gate` (passes once a day in the 5 minutes after the forecast check time, default 21:30) → `heat-fc-get` (`weather.get_forecasts`, hourly, `weather.forecast_home`; response via `outputProperties` valueType `results`) → `heat-fc-fn` → notify (sub-zero only). The pre-heat decision lives in `flow.preHeat` (in-memory → lost on a restart between 21:30 and morning, fails safe to that day's normal wake time).
- Boost detection is poll-lag-proof: a manual setpoint is only treated as a boost once the flow's own last write has been confirmed by the thermostat.
- The status line is **capped at 100 characters** — that is the `input_text` limit, and Home Assistant *rejects* an over-long value, which would silently stop the ticker updating.
- **Ignores `house_mode` when its reason reads the literal `seeded` sentinel (23-09-2026).** `input_text.house_mode_reason`'s own configured `initial` value is the string `seeded` — it only ever appears when an HA Core restart's restore_state failed to bring back the real reason, which is the same moment `house_mode` itself can be wrong (see the House Mode section above). When it reads `seeded`, the controller holds the last house_mode value it trusted instead of acting on the fresh (possibly bogus) one.

# Camera Concierge — how it works

The 120-second incident window, the 60-second repeat-push gap, the 60-second front-door window and the 120-second car-deterrent cooldown below are the defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Cameras** section.

![The Camera Concierge flow in the Node-RED editor](docs/camera-concierge.png)

The **Camera Concierge** (tab `Camera Concierge`) is the sole handler of Frigate camera notifications. It turns Frigate detections into smart, consolidated phone alerts. It replaced six separate HA automations and the old package concierge.

## Prerequisites
Four things have to be in place before this flow does anything. Most "nothing happens" reports
come down to one of them.

- **The Frigate integration from HACS**, installed in Home Assistant. It is what serves the
  `/api/frigate/notifications/…` paths that every snapshot, GIF and clip link in this flow is
  built from, and the `camera.*` entities the tap opens. Without it the links have nothing on
  the other end. Note this is *not* the Frigate
  Proxy add-on, which only puts Frigate in the HA sidebar and plays no part here.
- **An MQTT broker** that both Frigate and Node-RED can reach, with Frigate publishing to it.
  The flow subscribes to `frigate/reviews`.
- **The `node-red-contrib-home-assistant-websocket` palette**, with its server config node
  pointed at your HA and holding a Long-Lived Access Token.
- **`NABU_URL`** set as an environment variable (see
  [Start here if you only want one flow](#start-here-if-you-only-want-one-flow)). It is just the
  base URL your phone can reach HA on, with no trailing slash. Never put a token in it: those
  notification paths are unauthenticated on purpose so the phone can fetch the image without
  logging in. If it is unset, the URLs start at `/api/` with no host and iOS reports
  "Failed to load attachment, unsupported URL".

**Alert severity is Frigate's call, not this flow's.** The flow only acts on `severity: alert`
and drops everything else, so if nothing arrives, check the `review` section of your Frigate
config first. That is where you list which labels count as alerts, and where `required_zones`
promotes an object to alert only once it enters a zone you care about.

## Signal it listens to
- **Primary:** MQTT topic **`frigate/reviews`** (broker from `MQTT_HOST`). Frigate only publishes a review at **`severity: alert`** when an object enters an alert zone — so masks/zones (e.g. the driveway car-mask) are honoured upstream, and the concierge only acts on real, zone-qualified events.
- **Secondary branches:** MQTT topic **`frigate/events`** for couriers and the bin lorry on the road zones, **`frigate/tracked_object_update`** for GenAI descriptions, HA websocket for the postman sensor, and the patio door switch state.

## Turning a detection into a notification
For each `frigate/reviews` message the flow decides three things:

1. **Relevant?** Only `severity: alert`. Rear cameras are **dropped entirely while the patio-door NFC switch is on** (`input_boolean.patio_door_open`).
2. **Kind** (first match, in order): **Person → Vehicle** (car/truck) **→ Motorcycle → Bicycle → Package → Umbrella** — the six Frigate alert labels. Each kind is tracked separately.
3. **Zone:** **Front** (`Front_Car` + `Front_Van`), **Doorbell** (on its own), or **Rear** (`Rear_Door` + `Rear_Shed`).

Each unique **(zone + kind)** opens an "incident" (120-second window). So a person out front *and* at the doorbell = two notifications ("Person — Front", "Person — Doorbell"); a person and a vehicle out front = two more.

## The notification — three stages, one notification
All stages share the same notification **tag**, so they update in place rather than stacking:

1. **Immediate text** — fires the instant the review starts, **no image**, so the alert lands without waiting on a download (e.g. "📷 Person — Front").
2. **Snapshot** — a still frame attached as soon as Frigate has it (fast).
3. **GIF** — the animated preview replaces the snapshot when the review ends.

If more cameras in the same zone+kind see it, the notification **updates its camera list** instead of firing new ones.

## Which camera's view you get
Within a zone the snapshot, GIF, live view and clip all come from the camera that **detected first** — the one that opened the 120-second incident (shed-first → shed's view, door-first → door's view). The notification text still lists every camera that saw it.

## Tapping the alert
Tapping the notification opens that camera's **live view** in the HA app: its More Info panel, via `clickAction`/`url` = `/?more-info-entity-id=camera.<name>`, where `<name>` is the Frigate camera name in lower case (how the Frigate integration names its camera entities). Every push carries it, including the first text-only one and the named doorbell push.

A **Clip** action button opens the **event clip** (`clip.mp4`) of that first-detecting camera. It is there whenever the alert has a Frigate event behind it, but the clip only loads once the event has finished.

## Who gets what
- **Phone push** (text → snapshot → GIF) → everyone with the **Camera / Doorbell** toggle on in the
  [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow).
- **Doorbell + a recognised face** — if Frigate face recognition has named the person (`sensor.doorbell_last_recognized_face`), the doorbell push (same notification, updated in place) is titled **"👤 \<name\> at the doorbell"**.
- **GenAI description** — if Frigate's GenAI is on and sends a description for a doorbell person alert the flow already pushed, that push is updated in place with the description as its text, keeping the picture, the live-view tap and the Clip button. With GenAI off in Frigate this branch simply never fires.
- **Doorbell + person** also casts a snapshot to the **kitchen display** (20 s) and an overlay on the **Shield TV**. This only fires for an arrival. If the front door is open, or closed less than 60 seconds ago, both popups are skipped, because whoever is on camera has already come through it. When the display turns off, the snapshot in `/config/www` is overwritten with a placeholder (`doorbell_blank.jpg`), because HA serves `/local/` without authentication. Put any small image there under that name first.
- **Doorbell pushes are held back on an exit too** — all three kinds, latched for the whole incident so the late GIF cannot slip through alone. `house_mode = Away` overrides it.
- **Couriers** (DPD/GLS/Amazon/UPS/FedEx/DHL/An Post on the front cameras) → spoken **"\<courier\> has landed"** on the home audio group — suppressed when `house_mode = Sleeping`.
- **Postman** at the doorbell → spoken **"the postman has been detected"** — suppressed when `house_mode = Sleeping`.
- The two TTS branches share a 2-minute cooldown so one An Post delivery never announces twice.
- **Bin lorry** on the road zones on a bin day (`calendar.panda_waste` has a collection today) → spoken **"It looks like the bins are being collected"**. Two lorries come on bin day (compost, then waste and recycling), so it announces up to twice a day, at least 10 minutes apart. Suppressed when `house_mode = Sleeping`.
- Every camera push goes out with `priority: high` and `ttl: 0`, so Android delivers it straight away even when the phone has been idle with the screen off. Phone pushes are not affected by Sleeping. That suppression only applies to the speakers.
- When `house_mode = Away`, camera pushes move to a dedicated high importance “Cameras Away” channel with a ⚠️ title. **Person** alerts go further: they play through the Android **alarm stream**, so the phone rings even on vibrate or silent. They also carry `alert_once`, so each alert rings once and the snapshot and GIF updates that follow arrive silently. A person in a second zone is a separate alert and rings again.

## Person-at-the-car deterrent
Unless it is switched off on the Household Config dashboard → **Cameras**, when `house_mode = Sleeping` (and it is not between the end time set there, 08:30 by default, and the start of the Sleeping window) a **person** detected in the front car or van focus zone triggers a deterrent: sitting-room and hallway lights strobe and a warning is announced on the bedroom and sitting-room speakers. A 120-second cooldown prevents repeat triggers from the same event. Tied to Sleeping mode rather than a fixed clock window so it responds to when the household actually goes to bed. Every candidate event (fired or not) now logs the live `house_mode` value it saw (`[car-deterrent] …`), so a mismatch between this tab's cached mode and reality shows up immediately instead of needing to be reconstructed from logs afterwards.

## Anti-spam / suppression
- Rear silenced while the patio-door switch is on.
- Doorbell silenced on an exit: while the front door is open, or for 60 seconds after it closes, the Shield overlay, the kitchen display and all three doorbell pushes are held back. `house_mode = Away` overrides it. The verdict is latched per incident so the late GIF push cannot arrive on its own.
- Courier, postman and bin lorry TTS silenced when `house_mode = Sleeping` (push still goes to phones).
- Per-incident grouping (multiple cameras = one notification).
- 120 s incident window + courier/postman cooldowns to avoid repeats.

## Behind the scenes
- Every action is logged to `data/camera_concierge.log` (tags `push-grp` / `push-grp-snap` / `push-grp-gif:<cam>`, etc.).
- Whole flow version-controlled in this repo (`colfin22/node-red-config`, nightly git backup); the LXC is also in the PBS nightly backup.

### Implementation notes
- Real Frigate camera names are **title-case**: `Doorbell`, `Front_Van`, `Front_Car`, `Rear_Door`, `Rear_Shed`.
- Notify `data` must be built with explicit JSONata (`{"title":…, "message":…, "data":…}`) — otherwise the nested `data` (image/clickAction) gets flattened.
- `house_mode` is mirrored into flow context (`flow.house_mode`) so the courier/postman TTS suppression and the person-at-the-car deterrent can read it cheaply. A `server-state-changed` watcher updates it on every change (**with `for:0, forType:num` — a missing/empty `for` throws `ConfigError: Invalid config value for 'for'` on every change**), and a startup inject → `ha-get-entities` → function seeds the current mode on restart. The watcher uses `outputInitially:false`, so the **seed is what keeps Sleeping-based behaviour correct after a Node-RED restart mid-Sleeping/Away** — the seed's `ha-get-entities` **must** output to `msg.payload` (`outputLocationType:msg`, not `none`) or it silently falls back to a default.
- The **front door** is mirrored into flow context the same way (`flow.front_door` = `{state, at}`), because `cam-fn-review` fires the instant the MQTT review lands and fetches no entity states, so it cannot look the door up itself. Same watcher plus 120 second seed shape, same `for:0` and `msg.payload` requirements as above. The seed takes its timestamp from the entity's `last_changed`, the watcher from the moment the event arrives.
- The doorbell exit gate **latches its verdict per incident** rather than re-checking each push. Measured over ten real incidents the GIF push landed 44 to 159 seconds after the first one, always past the 60 second window, so a per-push check would silence the openers and then let a lone GIF through. The latch expires after 10 minutes.
- The doorbell exit gate keys off the **incident tag prefix** (`frig_doorbell_`) rather than the camera name, because all three push families carry that same tag and none of them carries the camera in a single common field. That is what lets one gate cover all three without editing any of the three source nodes.
- Push priority and the Away alarm stream are set in `cam-fd-gate`, the last node before dispatch, because every phone push passes through it. The Away boost node only sees the grouped review pushes, so the named doorbell push and the description push would otherwise miss it. Person alerts are recognised by their tag prefix `frig_<zone>_person_`.
- Since Frigate 0.18 a courier van arrives on `frigate/events` as label `car` with the brand in `sub_label` (sent as `[name, score]`), not as label `an_post` or `dpd`. The courier function reads the brand from `sub_label` and still accepts it as the label, so it works either way.
- Context keys derived from review ids are sanitised (dots → `_`) because Frigate review ids contain a dot (which Node-RED would otherwise treat as a nested-context path).

# Infra Watchdog — how it works

The escalation timings (90-second grace, 10-minute escalation, 15/60-minute repeats, 3-down big-outage threshold) are defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Infra** section. `maintenance_mode` still silences everything.

**Uptime Kuma** posts every monitor up/down event to a webhook in this tab (`/uk-event`). The watchdog turns those raw events into escalating alerts rather than one-ping-per-flap:

- **Tier 1** — phone push on first confirmed down.
- **Tier 2** — still down after the escalation window → repeat push **+ a spoken announcement** (voice only while someone is home).
- **Tier 3** — long outages re-alert on a slow repeat so a dead service can't be silently forgotten.
- Recovery sends an "up again" push and resets the monitor's state machine.
- **Quiet hours (22:00–07:00 by default)** hold non-urgent noise; anything still outstanding is delivered in an **overnight summary at the end of quiet hours** (07:00). The window is set on the Household page → **Infra** and is shared with Infra Health & Alerts.
- The spoken announcement only plays if someone with **Infra alerts** on (on the dashboard) is home, and never during quiet hours on the house clock.
- While `maintenance_mode` is on, notifications are suppressed but the state machines keep running — anything still down when maintenance ends re-alerts on its next repeat. **When maintenance switches off, the watchdog also re-polls the uptime monitor's status page and injects a synthetic up-event for every monitor currently up** — this clears any down-state whose recovery happened during the window (the monitor's own maintenance window pauses its webhooks, so those recoveries would otherwise be missed and cause false "still down" alerts).

- **Every 5 minutes** the same status-page check runs on its own, so a recovery whose webhook never arrived can't leave a monitor stuck as down.
- After a Node-RED restart, monitors that were down get their escalation timers back rather than starting from scratch.
- That check reads the monitor list from the Uptime Kuma status page (`KUMA_STATUS_URL`), so **only monitors published on the status page can be cleared this way** — put every monitor on it. A short list of core monitors (`CORE` in `iw-engine`) gets the faster 15-minute repeat — edit it to match your own monitor names.

Uptime Kuma stays the source of truth for *reachability*; the flow below handles *health*.

# Infra Health & Alerts — how it works

The thresholds in the rule engine (CPU / memory / disk %, how long a value must stay high, PBS storage, disk temperature, Frigate disk, camera-offline time, Nextcloud free space) are defaults; they are set on the [Household Config dashboard](#household-config-dashboard--who-gets-what-without-editing-a-flow) → **Infra Health** section. The quiet hours are shared with the Infra Watchdog and set in the **Infra** section.

One tab consolidates what used to be eleven separate HA infrastructure-alert automations. Every alert is titled **`[Category] Subsystem: detail`** (categories: Health / Backup / Monitoring / Service) and lands on a phone with a matching Android notification channel + group, plus a line in a log file.

**Inputs:**
- **Sensor-driven rules** — a `server-state-changed` watcher over ~40 entities feeds a rule engine (disk usage, pool health, service states, rsync failures…) with per-rule thresholds, sustain times and de-duplication.
- **Webhooks** — scripts elsewhere post their outcome straight to an HTTP-in endpoint here:

  | Endpoint | Posted by |
  |---|---|
  | `/ih-truenas-backup` | TrueNAS config backup (updated / unchanged / failed) |
  | `/ih-mikrotik-backup` | MikroTik config backup |
  | `/ih-restic-failed` | restic backup failure, per dataset |
  | `/ih-nextcloud-db-dump-failed` | Nextcloud database dump failure |
  | `/ih-esbn-download` | ESB Networks smart-meter download, failure or warning |
  | `/ih-utility-bills` | utility-bills script: bills that could not be read, or a crashed run |
  | `/ih-panda-invoices` | panda-waste-data-scraper: Panda invoice or bin weight run failure |
  | `/ih-zabbix` | Zabbix problem and recovery events (Information severity is logged, not pushed) |
  | `/nr-backup-alert` | this repo's own nightly backup, when its secret scan blocks a push |

  Every call to these endpoints, to `/uk-event` and to the Paperless tab's `/ih-paperless-doc` is also logged with its source address to `data/webhook_sources.log` — temporary, to build an allow-list.
- **Backup watchdog** — at 07:30 it queries the Proxmox API on every node in `PVE_NODES` for the vzdump task list and alerts **only on failures**, when a node has no backup finished in the last 26 hours, or when the Proxmox API can't be read for a node (the read-only API token comes from the gitignored `.env`).
- **Node-RED's own errors** — every tab has a catch node linked to one function here, which pushes `[Node-RED] <node name>` with the error text, at most once per failing node every 30 minutes. A failed Home Assistant call (an unknown notify service during an HA restart, say) no longer shows up only in the container log.

**Delivery:** shared quiet-hours gate — alerts inside a person's quiet hours (default 22:00–07:00 at their local time, Household page → Infra) are held by `sf-dispatch-notify` and sent at the end of that person's window with the original trigger time in the title; `maintenance_mode` drops alerts entirely (logged, not pushed) while planned work is under way. An alert that carries a `url` gets it as the notification's tap action (the Paperless tab uses this; held alerts keep it through the flush). The Paperless tab hands its alerts to this same delivery over a link node.

# Paperless — how it works

A small tab that turns a [Paperless-ngx](https://docs.paperless-ngx.com/) workflow webhook into a phone push for **documents that arrive by email** — `[Paperless] <correspondent>` with the document title, tapping it opens the document. Delivery is the Infra Health & Alerts one (above): quiet-hours hold and flush, maintenance mode drops it, infra-alert phone only.

**In Paperless — two workflows:**

1. **Tag emailed documents** — trigger *Consumption Started*, source *Mail Fetch*, filename `*` → assign a tag `email`. Only consumption-started triggers can filter on the source; *Document Added* triggers ignore it, which is why the tag is needed.
2. **Notify** — trigger *Document Added*, has tag `email` → action *Webhook*: POST to `http://<node-red>:1880/ih-paperless-doc`, **Use parameters** + **Send as JSON**, parameters:

   | Parameter | Value |
   |---|---|
   | `title` | `{{ doc_title }}` |
   | `correspondent` | `{{ correspondent }}` |
   | `id` | `{{ doc_id }}` |
   | `url` | `https://<your-paperless>/documents/{{ doc_id }}/details` |

   Give it a higher order than your title and filing workflows, so it sends the final title.

**In Node-RED:** the function builds the alert (empty correspondent → `No correspondent`, one notification tag per document) and only uses `url` as the tap action if it is a plain `http(s)` link. The link comes from Paperless rather than being built in the flow: `{{ doc_url }}` only works when Paperless has `PAPERLESS_URL` set, and this way no hostname lives in the flow.

# Doorbell Webhook — how it works

A small tab for a Reolink video doorbell, which calls a webhook itself when the button is pressed, so nothing has to hold a connection open to it.

- The doorbell's webhook setting points at **`POST /doorbell`** on Node-RED (no username or password). The flow always answers 200. The camera's **push** switch must stay on, or it sends no webhook at all.
- A call with `alarm.type` = `VISITOR` (Reolink's name for a button press) pushes **"🔔 Doorbell — Someone pressed the doorbell"** to everyone with **Camera / Doorbell** on. If the Household config has not loaded yet it goes to one fallback phone, so a press is never lost. Repeats within 15 seconds are logged but not pushed.
- The push uses `priority: high`, `ttl: 0` and the Android **alarm stream**, so it rings on silent or vibrate. It carries a picture from the camera entity, and tapping it opens a doorbell dashboard view.
- **Who is there:** the press also asks [LLM Vision](https://github.com/valentinfrlch/ha-llmvision) for one short sentence about the picture, and updates the same notification with it without ringing again. An empty answer, a failure or an answer later than 60 seconds leaves the first push as it was.
- Each pushed press fires a `doorbell_ring` event in Home Assistant, for a history page.
- Every call, pushed or not, is logged with its source address and raw body to `data/doorbell_webhook.log`, so you can see exactly what your doorbell sends.
- The front-door exit guard in Camera Concierge does not apply to a button press.

# HA notifications — how it works

Home Assistant automations send a phone push through Node-RED by firing the `home_notify` event, so the Household page decides who gets it and each person's quiet hours apply. Event fields:

| Field | Meaning |
|---|---|
| `group` | `home` = whoever has Home reminders on, held in quiet hours. `home_urgent` = the same people, any hour. `people` = the person ids in `people`, held in quiet hours |
| `title`, `message`, `data` | As for a `notify` call |
| `house_time` | The time was chosen for the house, so anyone on the house clock gets it on time even inside quiet hours |
| `home_only` | Only people at home at send time and at release time |
| `once_per_day` | A key. Each person gets that key once per house calendar day |

**Only when home** on the dashboard does not apply here; use `home_only`. Alerts that must arrive at any hour with Node-RED down stay as direct `notify` calls in Home Assistant.

# Assist History — how it works

A read-only lookup for a Home Assistant voice assistant ("has anyone been at the door today?"). HA calls it with a `rest_command` wrapped in a script the assistant can use.

- **`POST /assist/history`** with the header `x-assist-token` matching `ASSIST_HISTORY_TOKEN`. Anything else gets a 403.
- Body: `what` (`cameras`, `doors` or `both`), `hours` (1 to 168, default 24) and an optional `target` (a camera, an object label or a door name).
- **Cameras:** Frigate events through Home Assistant, repeat sightings within 2 minutes joined into one visit, plus button presses from the doorbell log.
- **Doors:** door and window openings from the HA recorder, and anything still open.
- The reply is a short JSON summary with times in Irish local time.

# Shared subflows

Two subflows are used across the tabs:

- **`dispatch: notify (person_config)`** — turns one message into one per recipient: everyone with a given Household toggle on, or a list of people. It handles **Only when home** and per-person quiet hours (send, hold until the window ends, or drop).
- **`seed: entity → context`** — reads one entity into flow or global context at startup and every 120 seconds, so a restart or a missed event corrects itself.

---

## Rebuilding my own instance

The restore steps, what is and is not tracked, and how the nightly backup works have moved to
[RESTORE.md](RESTORE.md). You do not need any of it to use a flow.

## Licence
Built by Colm Finn — [MIT licensed](LICENSE).
