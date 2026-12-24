# Changelog

## 2026-12-24

- ✨ Added an editable midnight Sleep Mode start fallback. It activates only when the user is home, Work Schedule Mode is not Sick, Sleep Mode is still off, and `calendar.shifts` has no event for the day; it calls the existing Sleep Mode activation script.

## 2026-12-19

- 🐛 Gave open-window TRV confirmation six 15-second checks before alerting, allowing more time for slow devices to report the 4 °C target.

## 2026-12-07

- ✨ Added a configurable daily Sleep Mode fallback, initially 12:00, exposed in the Sleep, Alarm & Pills dashboard card and routed through the existing shutdown script.

## 2026-11-30

- 🧹 Reorganized the Rooms dashboard view: all three thermostat cards are at the top; the three consistently named room sensor columns and battery readings are grouped below under `Sensoren`.
- 🧹 Unified the room labels as `Wohnzimmer`, `Arbeitszimmer`, and `Schlafzimmer`; retained the Volumio media controls in the Arbeitszimmer column.
- 📝 Added `dashboards/rooms.yaml` as a versioned mirror of the storage-managed live view.
- 🧹 Widened the top thermostat cards into two columns while keeping the sensor room columns at three.
- 🎨 Set each thermostat card to span the full width of the `Heizungen` section; sensor columns remain three wide.
- 🧹 Set the heater and sensor grids themselves to span all 12 section columns, with three room columns each.
- 🐛 Expanded both Rooms sections across all three view columns and each inner grid across 36 grid units, so heaters and room sensors use the full available page width in three equal columns.

## 2026-11-25

- 🐛 Moved quiet-hours alarm detection to Alexa next-alarm sensor changes so the S25 is notified before Home Assistant sends the delete command, without depending on Alexa voice-history events.
- ✨ Added a temporary dashboard override that preserves early alarms during quiet hours and resets when the configured quiet period ends.
- 🐛 Aligned the repository helper key for the quiet-hours end with the live entity ID `input_datetime.echo_quiet_end`.
- 🐛 Kept Echo announcements at Night Volume until the alarm or no-alarm fallback, in addition to the fixed quiet interval.
- ✨ Grouped the editable quiet-hours start and end in the Home dashboard’s Echo & Light card.

## 2026-11-24

- 🐛 Echo announcements and volume scheduling now respect a configurable night window from 22:00 to 07:00 by default; the night level cannot be raised during it.

## 2026-11-21

- 🐛 The tomorrow overview now retains the scheduled shift label while marking Sick mode as suppressing the alarm.
- 🐛 Suppressed shift-start and morning pill announcements when Samsung Work Mode is already active.
- 🐛 Work-Mode-only DND now stays on the Snom; Samsung follows scheduled or global DND and Sleep Mode without inheriting the Work Mode request.

## 2026-11-20

- ✨ Added a configurable 0–10 minute lead for the Work SIM voicemail-off prompt before early and late shifts; the default is three minutes and the helper is available in the Home dashboard.

## 2026-11-11

- 🐛 Fixed shift status summaries so Sick mode overrides overlapping shift titles, and added a dedicated **Heute prüfen** dashboard action that refreshes today's read-only calendar summary.

## 2026-11-10

- 🐛 Fixed the hallway “All Off” action to target current Shelly relay entities directly, including both kitchen channels (ceiling light and extractor hood) and both living-room outputs.
- 🐛 Fixed both hallway master-light buttons: “All On” now includes every available light entity and current Shelly lighting relay, while “All Off” uses the same targets. Replaced stale device IDs, corrected the WLED preset entity, and allowed a new button press to supersede the delayed preset action.
