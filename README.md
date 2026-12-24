# Home Assistant shift automation

> **Language:** English · [Deutsche Version](README.de.md)

This repository contains the Home Assistant configuration for calendar-based work shifts, alarms, phone modes, heating, Echo devices, reminders, and lighting. Helper values are edited in the Home Assistant UI; the values below are a snapshot of the live instance checked on **2026-10-28**.

## Project layout

- `configuration.yaml` includes the automation, script, template, and scene files.
- `automations.yaml` contains the shift, heating, lighting, presence, and device automations.
- `scripts.yaml` contains reusable scripts, including retrying Shelly TRV commands and Echo announcements.
- `templates.yaml` contains derived status entities.
- `dashboards/` contains reviewed Lovelace card fragments and `rooms.yaml`, a versioned mirror of the live Rooms view. The live dashboard uses Home Assistant storage mode, so these files are not loaded automatically.
- [Helper names](docs/helper-names.md) lists the GUI labels and purposes of the helpers.

Credentials, databases, backups, logs, and `.storage` are intentionally excluded from Git. Keep credentials in Home Assistant's local `secrets.yaml`.

## A respectful nod to Hacker Scripts

With affectionate admiration for [NARKOZ/hacker-scripts](https://github.com/NARKOZ/hacker-scripts), this project brings that automation-first spirit home: the calendar plans the morning, Echo gives the cue, the TRVs warm the right rooms, and a bedside lamp waits one minute before making its dramatic entrance. A very polite cron job, with considerably more radiators.

## How the schedule works

`calendar.shifts` is the source of truth for scheduled shifts. Calendar events may be all-day or span multiple days, so the automations query the relevant date with `calendar.get_events` instead of relying only on the current calendar state.

The work schedule mode is currently **Automatisch**. On weekdays, explicit `Frühschicht` and `Spätschicht` events drive the work-phone mode and shift schedule. Explicit `Freischicht` and `Support Standby` events use the free-shift clock for the alarm, sleep/DND schedule, pill reminders, and shift-start announcement; the Samsung Work Mode automation itself currently handles only early and late shifts. `4TW-Frei` and `Urlaub` are days off. Saturdays and Sundays never get a work alarm. A Bavarian public holiday does not suppress a shift that is explicitly present in the shift calendar. With no shift event, no Alexa alarm is set. An ordinary unmarked weekday may use the free-shift heating schedule, but weekends, marked days off, public holidays, and sick mode follow their own heating rules. In `Krank` mode, Home Assistant cancels active Alexa alarms and does not schedule a new one. The next-day overview marks an existing shift as `… · Krankmodus · kein Wecker`; without a shift entry it shows `Krank · kein Wecker`. A `Krank` calendar entry with the work mode still set to `Automatisch` is displayed as a mode mismatch; it does not itself change the mode or suppress work automations. Sick mode also suppresses calendar-driven Sleep Mode and new automatic DND activations, Work Mode starts, and work-related announcements. An existing DND state is not turned off automatically. Manual Sleep Mode and DND controls and the sick heating profile remain available.

When multiple `calendar.shifts` events cover the same day, schedule selection uses this fixed priority: **Frühschicht > Support Standby > Freischicht > Spätschicht > 4TW-Frei > Urlaub**. A work event therefore wins over `4TW-Frei` or `Urlaub` on the same day. `Support Standby` and `Freischicht` use the free-shift times; if `Freischicht` and `Spätschicht` overlap, the free-shift schedule wins. This selection is used for the dashboard status, alarm, and calendar-driven sleep, DND, Bluetooth, reminder, and heating schedules.
For scheduled early and late shifts, Home Assistant announces the Work SIM mailbox-off prompt before Work Mode starts. `input_number.work_sim_voicemail_disable_lead` sets this lead (3 minutes by default, 0–10 minutes in 1-minute steps); zero prompts at shift start. A manual start through the Work Mode dashboard tile prompts immediately, and ending Work Mode still prompts to enable voicemail. The S25 receives a Yes/No notification; Yes opens the dialer, where the work SIM and call must still be confirmed. `input_number.work_sim_voicemail_prompt_timeout` controls how long that notification stays available (10 minutes by default). Home Assistant cannot read the dialer response or confirm the carrier setting.
The **Home 🏠** dashboard's Shift times & phone card also provides separate actions to request enabling or disabling forwarding manually. These actions do not change Work Mode; they send a timed phone prompt that opens the dialer only after confirmation.

The main time calculations are:

```text
alarm time       = shift start - alarm lead
bedtime          = alarm time - sleep duration
wind-down        = bedtime - wind-down lead
DND starts       = bedtime - DND lead
morning pills    = shift start - morning pill lead
bedtime pills    = bedtime - bedtime pill lead
BT disconnect    = selected schedule: alarm - BT alarm lead, bedtime + BT sleep delay, or fixed time
BT connection    = bedtime + BT connect delay; retry until source confirms, within configured attempt limit
wake lights      = alarm time + wake light delay
```

In the Home Assistant UI, `Lead` means before the reference event and `Delay` means after it. The helper stores the time amount; the automation subtracts a lead and adds a delay. Existing entity IDs still contain `_offset` in places so automations remain compatible; those IDs are technical references, not the visible timing direction. `sick_temp_offset` is a temperature difference, and `sleep_duration` remains a duration.

`input_select.bt_disconnect_mode` offers three schedules and starts as `Zum Schlafen` after a Home Assistant restart. `Zum Wecker` uses the calculated alarm time minus `bt_disconnect_offset`; its calendar-based path applies to scheduled early, late, free shifts, or Support Standby, but not weekends, `4TW-Frei`, or `Urlaub`. `Zum Schlafen` disconnects after `bt_sleep_disconnect_offset_hours` from the actual Sleep Mode activation, whether manual or calendar-driven, so it also works on `4TW-Frei` and days with no shift entry. If Sleep Mode is switched off before the delay ends, the pending disconnect is canceled. If the configured phone reconnects to the bedroom Echo while Sleep Mode remains active, the same delay starts again before disconnecting it. `Zur Uhrzeit` uses the daily `bt_disconnect_time` (initial value 00:00). Bluetooth disconnects are suppressed in Sick mode. Home Assistant tells the bedroom Echo to switch to `Local Speaker`. The HA app cannot directly disconnect one paired Bluetooth device and does not switch Bluetooth off on the phone. After the configured connection time, Home Assistant checks the Echo's selected source and retries every `bt_connect_retry_interval` minutes until connected or the configured attempt limit is reached.

### Sleep Mode and alarm dismissal

Sleep Mode stays active when the Alexa alarm starts ringing at its scheduled time. It ends after the bedroom Echo alarm is dismissed; snoozing does not end Sleep Mode. As a daily safety fallback, an active Sleep Mode also ends at `input_datetime.sleep_mode_fallback_time` (initially 12:00). Both paths call `script.sleep_mode_end_now`, which resets Samsung Sleep Mode, its internal state, Snom DND, and the FRITZ!Box answering machines under the same override and sick-mode rules as manual shutdown.
At midnight, `input_datetime.sleep_mode_start_fallback_time` (initially 00:00) starts Sleep Mode if `calendar.shifts` has no event for the current day, `person.niwo` is home, and Work Schedule Mode is not Sick. It uses `script.sleep_mode_now` and does not restart an already active sleep period. The time is editable on the dashboard.

Alexa Media Player reports that an alarm was dismissed, but does not reliably identify whether dismissal came from a voice command or an app. In the normal flow, “Alexa, stop the alarm” triggers this automation; dismissing the bedroom alarm another way can also trigger it. The alarm must be dismissed, not snoozed.

### Alexa alarms during quiet hours

When a next-alarm sensor changes, `Alexa: Wecker in Sperrzeit blockieren (Universal)` checks its alarm time against `input_datetime.echo_quiet_time` and `input_datetime.echo_quiet_end`. If it falls inside the interval, the S25 first receives a notification with the time and the Echo that owns the alarm. Without an override, Home Assistant then sends the delete command to that Echo. This also catches alarms created in the Alexa app, provided Alexa Media Player updates the alarm sensor.

`input_boolean.alexa_alarm_quiet_override` temporarily allows alarms during quiet hours. When enabled, a detected alarm stays active and the phone reports that the override is on. The helper turns itself off when the configured quiet period ends; its state is restored across Home Assistant restarts until then. It is available in **Home 🏠 → Echo & Licht → Echo quiet hours**.

The notification runs before deletion and does not depend on Alexa voice-history events. Alexa Media Player exposes text fields such as the voice-command summary and response, but no voice recording as an audio attachment. The existing deletion action is an Alexa custom command, not a spoken Home Assistant confirmation.

```mermaid
flowchart LR
    A[Sleep Mode active] --> B{Bedroom alarm dismissed?}
    B -->|Snoozed or no| A
    B -->|Yes| D[End Sleep Mode]
    A --> C{Daily fallback reached?}
    C -->|No| A
    C -->|Yes| D
    D --> E[Reset Samsung, Snom, and FRITZ!Box under override rules]
```

```mermaid
flowchart LR
    C[Shift calendar] --> S[Shift start helper]
    S --> A[Alarm = start - alarm lead]
    A --> B[Bedtime = alarm - sleep duration]
    A --> L[Wake lights = alarm + wake light delay]
    B --> W[Wind-down = bedtime - wind-down lead]
    B --> D[DND = bedtime - DND lead]
    B --> BC[BT connect = bedtime + connect delay]
    A --> BD[BT disconnect schedule: alarm, bedtime, or fixed time]
    S --> M[Work Mode on at start, off at shift end]
```

The next-day alarm automation checks the calendar daily at **18:00**, refreshes `calendar.shifts`, queries tomorrow with `calendar.get_events`, and sends Alexa a custom alarm command. A separate status panel reports the shift and planned times. The **Home 🏠** dashboard also has **Heute prüfen** and a `Heute` row in the work-mode card. The button refreshes the calendar and queries today's concrete date range; it updates only today's schedule summary and does not set alarms or trigger Sleep Mode, DND, or device actions. The status/alarm check also verifies that the Alexa alarm exists before bedtime.

### Dashboard

![Home Assistant dashboard with overrides, tomorrow overview, status, Echo and light controls, sleep and alarm helpers, heating profiles, and shift times](docs/images/home-assistant-dashboard-2026-10.png)

This screenshot shows the live Home view on 2026-10-28. The Echo & Light card contains volume controls, the Bluetooth disconnect selector, connect timing and retry settings. The other cards group overrides, tomorrow's schedule, device status, Sleep Mode and reminders, heating profiles, and shift times. In this capture, the selected Bluetooth plan is `Zum Schlafen`. The separate Rooms view uses three equal room columns across the full available page width in both `Heizungen` and `Sensoren`; the battery list spans the page below. Room labels use `Wohnzimmer`, `Arbeitszimmer`, and `Schlafzimmer` consistently. The live storage-mode view is mirrored in `dashboards/rooms.yaml`.

The DND card shows the global DND requirement and per-device switches. A long press on the GNOME, Snom, or Samsung S25 switch resets that device's policy to `Follow global`; Echo switches remain individually controlled.

## Helpers and current values

All values in these tables are editable in Home Assistant. Ranges and steps are included where they are useful for understanding a setting. The sick-mode pill reminder is scheduled relative to the free-shift start using `sick_pill_offset`.

### Shift and clock helpers

| Helper | Current value | Purpose |
| --- | ---: | --- |
| `input_datetime.early_shift_start` | 08:00 | Early shift starts |
| `input_datetime.early_shift_end` | 16:30 | Early shift ends |
| `input_datetime.late_shift_start` | 09:30 | Late shift starts |
| `input_datetime.late_shift_end` | 18:00 | Late shift ends |
| `input_datetime.free_shift_start` | 09:00 | Start used by the free-shift schedule |
| `input_datetime.vacation_wake_time` | 09:00 | Wake time for the vacation profile |
| `input_datetime.alarm_setup_time` | 18:00 | Daily check for tomorrow's calendar and alarm |
| `input_datetime.phone_handover_time` | 13:00 | Phone handover reminder time |
| `input_datetime.echo_quiet_time` | 22:00 | Start of Echo quiet hours |
| `input_datetime.echo_quiet_end` | 07:00 | End of Echo night rest; Night Volume applies until then without exception |
| `input_datetime.echo_fallback_time` | 12:00 | Restore daytime Echo volume if no alarm is scheduled today |

### Relative timing helpers

| Helper | GUI name | Current value | Range / step | Used for |
| --- | --- | ---: | --- | --- |
| `input_number.alarm_offset` | Alarm lead | 1 h | 0–3 h / 0.25 h | Alarm before shift start |
| `input_number.sleep_duration` | Sleep duration | 9 h | 6–12 h / 0.25 h | Bedtime relative to the alarm |
| `input_number.wind_down_offset` | Wind-down lead | 3 h | 0–6 h / 0.25 h | Wind-down announcement before bedtime |
| `input_number.dnd_offset` | DND lead | 3 h | 0–4 h / 0.25 h | DND starts before calculated bedtime |
| `input_number.pill_morning_offset` | Meds morning lead | 0.25 h (15 min) | 0–2 h / 0.25 h | Morning pill reminder before shift start |
| `input_number.pill_bedtime_offset` | Meds evening lead | 0.5 h (30 min) | 0–2 h / 0.25 h | Bedtime pill reminder before bedtime |
| `input_number.sick_pill_offset` | Sick meds delay | 2 h | 0–6 h / 0.25 h | Sick-mode pill reminder after free-shift start |
| `input_number.work_sim_voicemail_prompt_timeout` | Work SIM mailbox prompt timeout | 10 min | 1–30 min / 1 min | Time to act on the prompt; delay before the status follow-up |
| `input_number.work_sim_voicemail_disable_lead` | Work SIM mailbox off lead | 3 min | 0–10 min / 1 min | Prompt to disable immediate voicemail forwarding before an early/late shift |
| `input_number.phone_handover_offset` | Phone handover delay | 5 min | 0–15 min / 1 min | Delay after phone handover time before announcements |
| `input_select.bt_disconnect_mode` | BT disconnect mode | Zum Schlafen | Zum Wecker / Zum Schlafen / Zur Uhrzeit | Select schedule; startup default after restart is `Zum Schlafen` |
| `input_number.bt_disconnect_offset` | BT alarm lead | 30 s | 0–120 s / 1 s | Disconnect before alarm for `Zum Wecker` |
| `input_number.bt_sleep_disconnect_offset_hours` | BT sleep delay | 1.5 h | 0–6 h / 0.25 h | Disconnect after bedtime for `Zum Schlafen` |
| `input_datetime.bt_disconnect_time` | Fixed disconnect time | 00:00 | Time of day | Daily fixed disconnect time for `Zur Uhrzeit` |
| `input_number.bt_connect_offset` | BT connect delay | 5 min | 0–20 min / 1 min | Connect the paired phone after bedtime |
| `input_number.bt_connect_retry_interval` | BT connect retry interval | 5 min | 1–30 min / 1 min | Wait between unsuccessful Bluetooth connection attempts |
| `input_number.bt_connect_retry_attempts` | BT connect retry attempts | 3 attempts | 1–10 / 1 | Total connection attempts, including the first |

A lead of zero for a pill reminder means “announce now” at the scheduled start/bedtime; it does not disable the reminder.

### Heating, Echo, and lighting helpers

| Helper | Current value | Range / step | Purpose |
| --- | ---: | --- | --- |
| `input_number.whz_target_temp` | 22 °C | 4–31 °C / 1 °C | Living room comfort target |
| `input_number.az_target_temp` | 23 °C | 4–31 °C / 1 °C | Office comfort target |
| `input_number.sz_target_temp` | 18 °C | 4–31 °C / 1 °C | Bedroom comfort target |
| `input_number.heating_min_temp` | 16 °C | 4–18 °C / 0.5 °C | Base target outside comfort windows with windows closed |
| `input_number.window_open_temp` | 4 °C | 4–5 °C / 1 °C | Target while a window is open; 4 °C is the off setting |
| `input_number.window_open_check_attempts` | 6 | 1–10 / 1 | Number of follow-up checks while a window remains open |
| `input_number.window_open_check_interval` | 15 s | 5–60 s / 5 s | Time between follow-up checks |
| `input_number.heating_preheat_offset` | 1 h | 0–2 h / 0.25 h | Preheat lead before a schedule event |
| `input_number.heating_cooldown_offset` | 0.5 h | 0–2 h / 0.25 h | Cooldown lead before shift end |
| `input_number.sick_temp_offset` | 2 °C | 0–5 °C / 0.5 °C | Additional heating in sick mode |
| `input_number.echo_announcement_volume` | 5 / 10 | 0–10 / 0.1 | Temporary volume for announcements |
| `input_number.echo_day_volume` | 4 / 10 | 0–10 / 0.5 | Daytime volume for all Echo devices |
| `input_number.echo_night_volume` | 3 / 10 | 0–10 / 0.5 | Quiet-hours volume for all Echo devices |
| `input_number.echo_wake_delay` | 15 s | 0–120 s / 5 s | Delay before the bedroom Echo display turns on after alarm dismissal |
| `input_number.wake_light_delay` | 1 min | 0–10 min / 1 min | Delay after calculated wake time before bedside and standing lights turn on |
| `input_number.motion_off_delay` | 2 min | 1–15 min / 1 min | Motion-light off delay |
| `input_number.hallway_light_max_on` | 10 min | 5–120 min / 5 min | Hallway light fail-safe maximum on time |

The full list of GUI helper names and purposes is in the [helper catalogue](docs/helper-names.md). Other relevant helpers include:

| Helper | Current setting | Purpose |
| --- | --- | --- |
| `input_select.work_schedule_mode` | `Automatisch` | `Automatisch`, `Freischicht`, or `Krank` |
| `input_select.whz_sleep_profile` | `Automatisch` | Living room heating profile during Sleep Mode |
| `input_select.enforce_sleep_reset_mode` | `Normally On` | Reset policy for the Enforce Sleep toggle |
| `input_select.snom_dnd_policy` | `Follow global` | Snom DND policy: Follow global, Force on, or Force off |
| `input_select.samsung_s25_dnd_policy` | `Follow global` | Samsung S25 DND policy: Follow global, Force on, or Force off |
| `input_text.samsung_work_mode_id` | `104` | Samsung Work Mode routine ID |
| `input_text.samsung_sleep_mode_id` | `100` | Samsung Sleep Mode routine ID |
| `input_text.bt_phone_source` | Paired phone source, set locally | Bluetooth source selected on the bedroom Echo |
| `input_boolean.alexa_alarm_quiet_override` | `off` | Keeps alarms during quiet hours; resets automatically when quiet hours end |

Boolean helpers such as `input_boolean.sleep_mode_state`, `input_boolean.work_mode_state`, `input_boolean.dnd_override`, and `input_boolean.enforce_sleep` are state markers or dashboard controls. Their state changes at runtime and is not a schedule setting.

The single DND dashboard card starts with a read-only status row for the global DND request, shown as a yellow bell when active and a muted crossed-out bell when inactive, without an on/off label. A divider separates it from device switches for both GNOME accounts, Snom, Samsung, and Echo devices. Each device row's icon shows its reported DND state. GNOME, Snom, and Samsung switches set a per-device policy to Force on/off; long-press the row to return it to Follow global. The GNOME agents report actual desktop state through their read-back helpers. To update the GNOME agent for an account, run `python3 scripts/update_ha_gnome_dnd_agent.py` from this repository while logged into that account. Snom and Samsung policies are applied by Home Assistant and verified from their polled device states. Work Mode enables DND on the Snom only. With its policy set to Follow global, Samsung follows scheduled DND, Sleep Mode, and the master DND override; a Work-Mode-only DND request is not forwarded because the Android work profile handles notification exceptions. Echo switches control Echo DND directly and are intentionally independent of the global people-focused DND policy, so Alexa announcements remain available. The separate global DND override synchronizes the phone and GNOME DND without turning on Sleep Mode. When `input_boolean.enforce_sleep` is on, Sleep Mode runs the existing Alexa “Wohnzimmer aus” and “Arbeitszimmer aus” routines, switches off the other managed lights, and leaves the bedroom bedside lights and hallway lights on. Its reset policy is selected with `input_select.enforce_sleep_reset_mode`.

## Example schedules

These examples use the live values above. Wind-down and DND start on the previous evening. Calculated times wrap across midnight.

| Event | Early shift | Late shift | Free shift / Support Standby |
| --- | ---: | ---: | ---: |
| Shift start / end | 08:00–16:30 | 09:30–18:00 | Starts 09:00; end follows the configured shift duration |
| Alarm | 07:00 | 08:30 | 08:00 |
| Wind-down announcement | 19:00 (previous day) | 20:30 (previous day) | 20:00 (previous day) |
| DND starts | 19:00 (previous day) | 20:30 (previous day) | 20:00 (previous day) |
| Bedtime / scheduled Sleep Mode | 22:00 (previous day) | 23:30 (previous day) | 23:00 (previous day) |
| Bedtime pill reminder | 21:30 | 23:00 | 22:30 |
| Phone connects to bedroom Echo | 22:05 | 23:35 | 23:05 |
| Additional Bluetooth attempts if needed | 22:10, 22:15 | 23:40, 23:45 | 23:10, 23:15 |
| Bluetooth disconnect (current selector) | 23:30 (previous day) | 01:00 | 00:30 |
| Bedroom wake lights | 07:01 | 08:31 | 08:01 |
| Morning pill reminder | 07:45 | 09:15 | 08:45 |
| Shift-start announcement | 07:55 | 09:25 | 08:55 |
| Phone morning check | 08:05 (early only) | — | — |
| Phone handover check | 13:05 | 13:05 | — |

In `Krank` mode, the pill reminder uses only `input_datetime.free_shift_start` plus `input_number.sick_pill_offset`: with the current values, 09:00 + 2 h gives **11:00**. A delay of 0 triggers exactly at the free-shift start. Times after midnight wrap to the following clock time. No calendar event is required, and this reference time does not create a work alarm.

The wake-light delay is one minute by default; setting it to zero turns the lamps on at the calculated alarm time. The shift-start announcement currently has a fixed five-minute lead in YAML. Samsung Work Mode turns on at the early/late shift start and turns off at its configured end. At the early start, the phone morning check follows five minutes later; there is no equivalent phone check at the late-shift start. Phone handover is announced at 13:05 only for early and late shifts; free-shift and Support Standby days never receive that phone-service reminder. When Samsung Work Mode is already active, Home Assistant skips both the five-minute shift-start announcement and the morning pill reminder.

### Gantt example: early shift

```mermaid
gantt
    title Early shift schedule (local time, example)
    dateFormat YYYY-MM-DD HH:mm
    axisFormat %H:%M
    section Previous evening
    Calendar check and Alexa alarm request :milestone, 2026-10-27 18:00, 0m
    Wind-down and DND start :milestone, 2026-10-27 19:00, 0m
    Bedroom preheat starts :active, 2026-10-27 21:00, 600m
    Bedtime pill reminder :milestone, 2026-10-27 21:30, 0m
    Sleep Mode and Echo quiet hours :milestone, 2026-10-27 22:00, 0m
    Alarm verification and bedtime announcement :milestone, 2026-10-27 22:00, 0m
    Enforce Sleep shutdown (if enabled) :milestone, 2026-10-27 22:00, 0m
    Mückenlampe off and bedroom Echo display off :milestone, 2026-10-27 22:00, 0m
    Phone connects to bedroom Echo (attempt 1) :milestone, 2026-10-27 22:05, 0m
    BT retry 2 if needed :milestone, 2026-10-27 22:10, 0m
    BT retry 3 if needed :milestone, 2026-10-27 22:15, 0m
    Echo Bluetooth disconnects (1 h 30 min after bedtime) :milestone, 2026-10-27 23:30, 0m
    section Morning
    Living room morning preheat :active, 2026-10-28 06:00, 120m
    Office preheat starts :active, 2026-10-28 07:00, 540m
    Alexa alarm and day volume :milestone, 2026-10-28 07:00, 0m
    Bedroom wake lights (1 min delay) :milestone, 2026-10-28 07:01, 0m
    Morning pill reminder :milestone, 2026-10-28 07:45, 0m
    Shift-start announcement :milestone, 2026-10-28 07:55, 0m
    Work SIM mailbox-off prompt (3 min lead) :milestone, 2026-10-28 07:57, 0m
    Work Mode and shift start; living room morning window ends :milestone, 2026-10-28 08:00, 0m
    Phone morning check (phone transfer and call forwarding) :milestone, 2026-10-28 08:05, 0m
    section Workday and evening transition
    Work shift :active, 2026-10-28 08:00, 510m
    Phone handover reminder :milestone, 2026-10-28 13:05, 0m
    Living room preheats for Feierabend :active, 2026-10-28 15:30, 390m
    Office cooldown starts :milestone, 2026-10-28 16:00, 0m
    Work Mode ends :milestone, 2026-10-28 16:30, 0m
```

Heating bars assume you are home and the relevant windows are closed. The office comfort window is 07:00–16:00; the living room warms 06:00–08:00 and again from 15:30 until Sleep Mode starts at 22:00. The bedroom preheats from 21:00 to the 07:00 alarm. Sleep Mode remains active while the alarm rings and ends after the bedroom alarm is dismissed. The Echo display then turns on after its separate 15-second `echo_wake_delay`.

## Heating and device behavior

- Home Assistant owns TRV scheduling; legacy Shelly profile automations are disabled. The active return-sync and Sleep Mode profile automations calculate targets from the calendar, mode selectors, time helpers, presence, and window sensors.
- During shift days, the living room and office use comfort windows around shift start and end. The office starts before work and cools down before shift end; the living room warms before the morning transition and before the end of work. The `Preheat lead` and `Cooldown lead` helpers set those windows.
- Outside comfort windows, closed-window rooms use `heating_min_temp`. An open window sets the affected TRV to `window_open_temp` (4 °C). The bedroom uses its comfort target during Sleep Mode and its calculated preheat window.
- On weekends and explicit `4TW-Frei`/`Urlaub` days, the automatic living room profile uses the vacation wake helper. The bedroom is still governed by Sleep Mode. On an ordinary unmarked weekday, heating can follow the free-shift schedule even though no alarm is set; public holidays are excluded from this fallback.
- In `Krank`, the alarm automation cancels Alexa alarms and does not schedule another one, and the sick temperature offset is added to heating targets. The living room continues its daytime heating behavior even with Sleep Mode on. Calendar-driven Sleep Mode and new automatic DND activations, Work Mode starts, and work-related announcements are suppressed. An existing DND state is not turned off automatically. Manual Sleep Mode and DND controls remain available. The sick-mode pill reminder runs independently of the calendar at free-shift start plus the configured delay.
- Shelly TRV commands use retry scripts that poll for the requested temperature and repeat until the device reports the target. When a window is open, a separate monitor checks the affected radiator using the two helpers above. If the reported target remains above `window_open_temp` after the configured checks, Home Assistant sends an alert to the Samsung phone and through Telegram. These check helpers are not shown on the dashboard. Window sensors are optional inputs to the heat decision; a sensor that is unavailable is not a required gate.
- Motion lighting keeps the kitchen and separate front/rear hallway zones on while motion is detected. A two-minute off delay is supplemented by the ten-minute hallway fail-safe. The hallway remote’s left “All On” button turns on all available Home Assistant light entities and the current Shelly lighting relays; the right “All Off” button turns them all off. The relay list includes both kitchen channels (ceiling light and extractor hood), the living- and bedroom-ceiling outputs, the office ceiling, and the LED controller. The WLED preset selection uses its actual `select.wled_voreinstellung` entity.
- `Home Leave - All` switches off the configured lights and non-workspace equipment while keeping PC/server and the protected workspace controls out of the away shutdown.
- At `echo_quiet_time` (22:00 by default), all Echoes switch to Night Volume through `echo_quiet_end` (07:00 by default). If the alarm or no-alarm fallback is later, announcements stay capped at `echo_night_volume` until that transition. The alarm, Sleep Mode, and volume-helper changes recalculate the schedule. The Home dashboard shows both editable quiet-hours times in Echo & Light; without an alarm, daytime volume returns at `echo_fallback_time` (12:00 by default).
- Spoken Alexa announcements use the shared output script and run only while `person.niwo` is `home`. When away or when presence is unknown, announcements are skipped before Echo volume or DND is changed; Alexa custom commands used for device control remain available.
- The bedroom bedside and standing lights turn on after `wake_light_delay` (currently one minute after the calculated alarm time). Separately, the bedroom Echo display turns on 15 seconds after alarm dismissal.
- Sleep Mode asks the office Echo to switch off the Popotan “Mückenlampe”; outside Sleep Mode it asks the same Echo to switch it on. The plug is controlled through Alexa custom commands rather than a native Home Assistant switch entity. The bedroom Echo display is switched off/on through Alexa commands around Sleep Mode and Home Assistant startup.
- Backup failures are reported through Telegram.

## Implementation note

The sick-mode pill reminder reads `input_number.sick_pill_offset` and uses `input_datetime.free_shift_start` as its reference. The previous helper-ID mismatch and late-shift reference are corrected in the repository configuration.

## Validation and Vibe-coding disclaimer

Validate YAML changes with Home Assistant's configuration check before reloading them. Changes to live devices should also be checked against Home Assistant state and the physical device response.

**Vibe-coding disclaimer:** This project was built with human direction, AI assistance, and a non-zero amount of digital voodoo. The AI can produce beautifully formatted nonsense, and the human can still miss it. Review the YAML, run the Home Assistant configuration check, and verify what the actual devices do before trusting an automation with your home.

Use this configuration at your own risk. Back up your Home Assistant setup first. Keep API keys, accounts, and desktop access under your control; do not hand them to generated code on faith. There is no warranty and no liability. If something starts beeping, heating, or otherwise improvising, check the configuration and the device before blaming the calendar. This is a personal setup, not a general-purpose Home Assistant package.

**Kurz gesagt:** No warranty. No liability. Just vibes.
