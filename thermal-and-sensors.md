# Thermal behaviour of a heavy-slab low-energy house, and sensors you can trust

## Measured time constants

From 56 days of summer data (room sensors + weather model) and 2.5 winters of InfluxDB history:

| Node | Time constant | What it means |
|---|---|---|
| Indoor air | τ ≈ 5–7 h (≈ 4 h phase lag behind outdoor) | what ventilation / night cooling acts on |
| Envelope, day–night | τ ≈ 55 h (IQR 43–81 h) | an 11 °C outdoor day/night swing becomes ~0.7 °C inside (93 % damped) |
| Structure | k ≈ 0.022 / day (τ ≈ 45 days) | passive cooling is negligible; a free-running house drifts only ~0.1 °C/day |
| Free-running, empty house (8 days, heating off) | ≥ 300 h | outdoor 12–31 °C, indoor 24.7–26.3 °C |

Method: amplitude ratio `f = 1/sqrt(1 + (2πτ/T)²)` with T = 24 h, cross-correlation for the lag, and a
first-order EMA fit for the free-running period. For model predictive control a 2R2C model
(air ≈ 6 h, structure ≈ 45 days) or a single node τ ≈ 55 h for 24 h planning works.

Practical consequences: full equilibrium takes ~3τ (days); one cool night does almost nothing to a hot slab;
heating "coasts" for a very long time — which is also why the boiler sees tiny loads in mild weather
(see [wolf-cgb2-ebus.md](wolf-cgb2-ebus.md)).

## Outdoor temperature: which sensor to believe

Clear morning comparison: boiler outdoor sensor 4.5 °C, car 6 °C, weather model 11.3 °C, ventilation unit
"outdoor" 14 °C.

- Weather models (gridded) miss local radiative cooling on clear nights by several degrees.
- The boiler sensor (on a south-west wall) is right at night and wrong only when the **sun is in the west**
  (azimuth ~240–300°): +1.7 °C on average, up to +9.7 °C.
- The ventilation unit's outdoor probe reads ~+9 °C at night (heated by the building) → unusable.

Template used: boiler sensor by default; with sun in the west, the lower of boiler and weather model;
weather model if the boiler sensor is stale > 2 h. The selected source is exposed as an attribute.

## Open-window detection without window contacts

Per room, keep 11 one-minute samples; state = max − current. A drop ≥ 0.7 °C in 10 min → setpoint 16 °C
for 30 min, extended while the drop continues, restored afterwards (max 2 h + a safety restore on restart).

Lessons from backtests:
- In mild weather (8–11 °C outside) an open window only costs 0.3–0.5 °C/h — fast thresholds miss it.
  Added a slow signature: −0.5 °C in 60 min with valve ≥ 20 %.
- "Closed again" = the room **rises** 0.3 °C from its minimum; a plateau proves nothing (warm slab).
  Measure that rise on the sensor's full history, not only at the controller's own cycles. A
  20-minute loop saw 20.8 → 20.9 °C and kept heating off for 3 h, with two false voice reminders. The
  history showed a dip to 20.6 °C one minute after detection and 21.0 °C forty minutes later. With
  the full history (`/api/history/period`, `significant_changes_only=0`), heating comes back at the
  first cycle after the real rise. Replayed on 9 detections: only the two missed closures change.
- Some windows are physically undetectable this way (room stable at setpoint, valve open). Only contacts
  would see them.
- **Showers fool it.** Steam pushes a bathroom sensor up by ~1 °C (21.3 → 22.3 °C in 12 min); the decay
  back to setpoint runs at −1.2 °C/h with the valve open, i.e. a textbook "open window". The room then
  sits at setpoint with heating cut, never "rises" again, and gets 3 h of false reminders. Fix: only
  suspend when the room is at least 0.3 °C **below** its setpoint. Replayed on a week of detections,
  this removed only the two bathroom false positives; real morning airing (bedroom 21.3 → 20.8 °C)
  is still caught.
- **So does the sun.** A south-west bedroom warmed by the afternoon sun to 24–25 °C (setpoint 21.5)
  then cooled by ≥0.7 °C in 10 min once the sun left: "open window", heating cut for 30 min, four
  afternoons out of ten. Same fix, applied to the Home Assistant automation as well as the agent.
  Replayed on 30 days (38 detections): the 4 sunny ones, 6 showers and 2 others disappear; all 13
  morning bedroom airings are kept. Trade-off: a real window opened in a room that is *above*
  setpoint is not cut on the first trigger, but the agent re-checks every cycle and catches it
  once the room falls 0.3 °C below setpoint.
- **A flat temperature proves nothing either way.** A slow bathroom, closed after a short airing, sat at
  20.5–20.7 °C for 3 h with the valve shut and never rose the 0.3 °C needed to end the suspension. The
  obvious rule, "no new minimum for 45 min = window closed", had already failed once: a bedroom with
  its window open all day stayed flat (20.0 → 19.9 → 20.1 °C) because the warm screed compensates.
  With temperature alone the two cases look identical. Fix: an actionable "Window closed" button on
  the suspension and reminder notifications. The `mobile_app_notification_action` event triggers an
  automation that writes `<entity_id>|<epoch>` to an `input_text`. The agent polls it every minute and
  restores the setpoint immediately, ignoring a confirmation older than the current suspension.
