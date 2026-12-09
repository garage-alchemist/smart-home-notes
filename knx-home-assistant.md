# KNX (MDT actuators) with Home Assistant — traps and fixes

*Keywords: MDT AKH-0800.03 AKH-0400.03 heating actuator, setpoint Home Assistant, Basis-Komfort,
Standby verschiebt Komfortsollwert, Linienkoppler Filtertabelle, Gira G1, knx telegram trigger,
position_state_address, unique_id _2.*

## 1. Make room setpoints writable (MDT AKH)

Symptom: changing a KNX `climate` setpoint in Home Assistant does nothing on the bus.

- A `climate` with only `target_temperature_state_address` is read-only. You need
  `target_temperature_address`.
- MDT AKH channels offer two setpoint mechanisms: **absolute** (DPT 9.001 "preset setpoint") and
  **shift** (DPT 1.007, ±0.5 K pulses, actuator is master). Many projects only expose the shift object,
  which does not map to a native HA climate.
- Fix per room in ETS: enable the absolute setpoint object on the channel (the shift object can stay; wall
  push-buttons keep working), give it a group address, partial download, then add
  `target_temperature_address` in HA. Add `temperature_step: 0.5` to match the actuator.

Validated by watching the bus: HA `Outgoing 3/3/x = 22.0` → actuator echoes the new value on its status GA.

## 2. ⚠️ Never write a setpoint while the actuator is in Standby/Economy

With MDT AKH set to *"setpoints dependent on comfort base"* (Standby = Comfort − 2 K) and *"reset comfort
after mode change"* **inactive**, writing an absolute setpoint during Standby **shifts the comfort base**.
Lived example: 21.5 °C written in Standby → at the next Comfort switch the room targeted **23.5 °C**.

Rule implemented in our agent: no setpoint write if the zone preset is standby / economy /
building protection.

Related: when a room drops to Standby for a short absence, the MDT PI controller loses its integral (valve
100 % → 0 % → restarts at ~20 %) and takes hours to recover in a slab. We only switch to Standby after
8 h of absence.

## 3. HA writes that never reach a device on another line (coupler filter)

Topology: HA on line 1.1 (IP tunnel), a Gira G1 panel on line 1.0, a KNX IP router `1.1.0` as coupler.
Values sent by HA on group 5 (CO₂, wind) never reached the G1; group 3 did.

- Cause: the coupler's filter table only routes GAs that ETS sees used on both sides. A GA used only by the
  G1 (line 1.0) is blocked when it comes from line 1.1.
- Fix: add a **dummy device** on line 1.1 in ETS (e.g. `1.1.250`), link the GAs to it, **download only the
  coupler's filter table**. Quick alternative: set group routing of the coupler to "route all".
- Second trap: the G1 decoded the CO₂ GA as **DPT 9.008** (2-byte float), not 7.001 as the ETS project
  claimed (740 ppm displayed as "7"). Send `2byte_float` from HA.

## 4. Triggering an automation from a raw group address

What did not work (HA 2026.5): `platform: knx.telegram` on a destination never fired; adding a wrongly
nested `event:` block to `knx:` **broke the whole KNX integration** (`Action knx.send not found`).

What works: declare a `knx.sensor` on the GA and trigger on its state.

```yaml
knx:
  sensor:
    - name: "Shutter scene"
      state_address: "2/5/0"
      type: "scene_number"   # DPT 17.001: byte 4 is decoded as scene "5"
```

Needs a restart (not just a reload). Same value twice = no state change = no trigger.

## 5. Shutter positions frozen in HA

Two conditions: `position_state_address` (DPT 5.001) in HA **and**, in ETS, the actuator's
"current position" object set to **transmit after movement has stopped** (flags C/T/L), then download.
Without the ETS part HA reads the position once at boot and then stays frozen.
KNX 0 % = open ↔ HA 100 = open — HA inverts natively.

## 6. The `_2` entity trap (unique_id changes)

For KNX `climate` and `cover`, the unique_id is built from the addresses (for covers:
`{move_long}_{position_address}`). Adding an address therefore creates a **new entity `xxx_2`** and leaves
the old one "unavailable" — dashboards and automations still point to the old one.

Fix: stop HA core, edit the unique_id in `.storage/core.entity_registry` to the future value, start again
(HA reuses the entity), or afterwards delete the orphan and rename `_2` via the WebSocket
`config/entity_registry/update`.

## 7. The ETS project is readable from HA — use it

`/config/.storage/knx/knx_project.json` contains group addresses, devices and communication objects with
flags (`write` = listens, `transmit` = sends). Before guessing what a group address drives, look it up:

```python
d = json.load(open('/config/.storage/knx/knx_project.json'))['data']
d['communication_objects']['1.1.5/O-xx_R-yy']  # name, flags, group_address_links
```

Diagnostics traps:
- `.storage/knx/telegrams_history.json` is flushed periodically — **not real time**. For live telegrams
  subscribe via WebSocket `knx/subscribe_telegrams`.
- "KNX bus did not respond in time" at startup is normal for command GAs without the read flag.
- To know whether something moved, use `last_changed`, never `last_updated` (attribute refreshes and KNX
  resyncs update the latter).

## 8. Pushing a room thermostat way up can leave its valve nearly shut for hours (MDT, observed)

*Keywords: MDT AKH PI controller, Stellgröße fällt, valve closes after setpoint change, integral wind-down.*

Observed (Nov 2026): a cold room's valve had been at **100 %** for days. Someone pressed "+" up to 26 °C;
the room didn't warm faster (the valve was already fully open). When the setpoint went back to 21.5 °C the
valve dropped to **10–16 %** within minutes and stayed there for hours, while the room was still **below**
setpoint. It only climbed back to 80–100 % overnight. Probable cause: the actuator's PI controller —
the integral part that had kept the valve open is discharged/reset by the large setpoint step. Not confirmed
in the MDT documentation.

Lesson: if a room is cold with its valve already at 100 %, don't raise its setpoint — the fix is warmer
supply water (heating curve / mixer correction) or hydraulic balancing.

## 9. Dimmers show as plain on/off in HA: the absolute-dimming object isn't linked (MDT AKD)

*Keywords: KNX light no brightness slider, brightness_address, Dimming absolute, DPT 5.001, relative dimming 3.007.*

Of 12 dimmer channels (3 × MDT AKD-0401.02) only 4 offered a brightness slider in HA. The others had only
**Dimming relative** (DPT 3.007, what wall push-buttons use) and **State of dimming value** linked. HA's
`brightness_address` needs a group address on the **Dimming absolute** object (DPT 5.001); the state value
object is read-only and can't be used to set brightness.

Fix: in ETS create one new GA per channel on `DimAbs_n` (object 5 / 37 / 69 / 101 on this device), do a
**partial download** of each actuator, then in HA add `brightness_address` (the new GA) and
`brightness_state_address` (the existing "State of dimming value" GA) and reload KNX. Re-importing the
project into HA (KNX panel home → "Import ETS project") is only documentation; it doesn't create entities.
The ETS project export in `.storage/knx/knx_project.json` (see §7) lists which objects are linked, which
makes finding the unlinked `DimAbs` objects a one-script job.

If a channel has no state objects linked (on/off and value), HA works optimistically: changes made at the
wall switch are not reflected.

## 10. A central Day/Night object goes silent when the old controller is removed

MDT push buttons and dimmers often listen to one central "Day/Night" group address (DPT 1.002, **Day = 1 /
Night = 0**). It dims their LEDs and displays and switches them to night behaviour. Here only the previous
controller wrote it. After the migration, the telegram log showed **no write at all** on that address for 10 days,
only a few unanswered `GroupValueRead`s from devices restarting after an ETS download. So every device stayed
on whatever value it last received. The old scenario draft even had the polarity backwards (it sent 1 for Night).

Replacement in HA:
- an `input_boolean` (on = Day);
- a `knx: expose:` of `type: binary` on that address. It sends on every state change and, with `respond_to_read`
  (default `true`), answers the devices' read requests after a restart;
- an automation that follows when it's actually dark: Night when the `sun.sun` `elevation` attribute drops
  below −6° (civil dusk, ~40 min after sunset in winter), Day when it rises above −6° (civil dawn). Use two
  `numeric_state` triggers on that attribute. Sunset itself felt too early, as it's still light outside. A `homeassistant` start trigger sets the right value after a restart. The old controller
  used a fixed 21:00, which is hours after dark in winter.

Update: in practice "Day" turns the push buttons' LEDs and backlight fully on, which is unwanted here. The
automation was removed and the address is held on **Night** permanently. The `input_boolean` stays off and the
expose remains, so devices still get Night when they read the address after a restart. Check what "Day"
actually does on your devices before automating it.

The group monitor (`knx/group_monitor_info` over the WebSocket API) shows the outgoing write right away. The
telegram database on disk is only flushed later.

## 11. Heating channels nobody looks at: corridors with an internal setpoint

Reading the ETS project (§7) for "which heated areas does HA actually control" turned up three channels
the HA climate entities never covered: a first-floor corridor, a dressing room and a second-floor hall.
The corridor and the dressing have their actual temperature and valve status on the bus, but **no setpoint
object is linked to a group address**, so their setpoint lives inside the MDT heating actuator and HA can
neither read nor change it. Their valves stayed at 0 % from October to December, even at 20.3 °C indoors
and −4 °C outside, so the internal comfort setpoint is probably 20 °C or lower. They hold 20.6–21 °C from
the neighbouring rooms. The second-floor hall channel has only its mode object linked: no temperature
input, so the actuator has nothing to regulate on.

Monitoring them needs no ETS change for the first two: read-only sensors, plus an alert if one stays
below 19 °C for 2 h or if a valve ever opens (a sign the actuator's parameters changed). For the hall,
several MDT "Push Button Lite … with temperature sensor" in the same areas have their temperature object
disabled: enabling it on the nearest button and linking it to the channel's actual-temperature input
(plus a GA on the valve status) gives both monitoring and real regulation.
