# Home Assistant pitfalls we actually hit

## 1. A `for:` state trigger never fires when the state is already there

```yaml
trigger:
  - platform: state
    entity_id: vacuum.x
    to: unavailable
    for: "02:00:00"   # never fires if the entity is ALREADY unavailable when the automation loads
```

A state trigger needs a transition. A monitoring alert stays silent exactly during the ongoing failure.
Pattern that works — poll, and let the *condition* measure the duration:

```yaml
trigger:
  - platform: time_pattern
    minutes: /30
condition:
  - condition: state
    entity_id: vacuum.x
    state: unavailable
    for: "02:00:00"          # here `for` evaluates the current duration
  - condition: template      # anti-repeat
    value_template: >-
      {{ this.attributes.last_triggered is none
         or (now() - this.attributes.last_triggered).total_seconds() > 43200 }}
```

## 2. YAML config silently ignored after HA imported it into a config entry (InfluxDB, 2026.9)

After upgrading, HA imported the `influxdb:` YAML block into a **config entry** (`source: import`).
From then on the YAML is **no longer read**: change `host:`, run `check_config`, restart — nothing changes,
no explicit error. The only hint, with `logger: homeassistant.components.influxdb: debug`:

```
Config entry 'homeassistant (...)' for influxdb integration not ready yet
```

Fix: stop core, edit `.storage/core.config_entries` (parse it with Python — `grep` on the JSON fails because
spacing varies), start core. Probably applies to other YAML-to-entry migrations.

## 3. `customize.yaml` does not rename MQTT-discovery entities

The entity registry wins. Rename via WebSocket `config/entity_registry/update` (`entity_id`, `name`).

## 4. ebusd App publishes values but no MQTT discovery

Without `--mqttint=/config/mqtt-hassio.cfg` ebusd publishes `ebusd/<circuit>/<msg>` but zero
`homeassistant/#` configs. Also enable `definition-retain = 1` and `def_global-retain = 1` in that file so
discovery survives HA restarts (here: 0 → 90+ entities).

## 5. HAOS update "installed" but still running the old version

Since HAOS 18.x the Supervisor writes the new slot, logs *"reboot required"* and **waits**. The update
entity already shows the new version. Check `/proc/cmdline` (`rauc.slot`) or `version_pending` in
`/os/info`, then reboot the host.

## 6. Energy dashboard picked the wrong sensors

The UI wizard chose the charger's own meter as grid import and an "always on" sensor as live power. Check
`energy/get_prefs`. In 2026.5 the `energy/save_prefs` grid schema is **flat** (`stat_energy_from`,
`stat_rate`, `power_config` on the source), not the older `flow_from[]` list.

## 7. Measuring things right

- Don't infer an event rate from a sensor that is only refreshed every N minutes (we "found" a 7.9 min
  boiler cycle that was the polling interval).
- A value that never moves for weeks is a sentinel, not a measurement.
- "Writes still work after the upgrade" proves nothing if the old and new config hold the same value.

## A low-battery alert can never fire on a dying cell

A battery Shelly H&T (Gen1) reported 87 % for weeks, then 45 % in a single step, then went
`unavailable` a day later. It never crossed the 15 % threshold, so the "battery below 15 %"
automation never ran and the sensor was silent for two days before anyone noticed. Lithium cells
collapse instead of fading. Watch for `unavailable` instead: alert after 6 h, plus a daily 9:00
reminder while it lasts (the daily trigger also covers a sensor that was already offline when the
automation was created). Over 30 days none of the three Shelly sensors had gone `unavailable` in
normal operation, so this does not produce false alerts.

## A sleep mat sends last night's data only when you get out of bed

An under-mattress sleep sensor (via its HA integration) uploads the night's summary at the moment you leave
the bed. A "good morning" summary triggered by the same "out of bed" event read the sensors 17 s before the
new night arrived, so it reported the previous night (5 h 54 / score 62 instead of ~7 h / 89). Fix: when the
trigger fires, hold the summary and re-check every minute. Send it as soon as any of the sleep sensors has a
`last_changed` at or after the get-up time minus 15 min. Check all of them: a score identical to the previous
night doesn't change its `last_changed`. After 10 min without fresh data, send the summary without the sleep
part rather than with stale figures.

## A tablet that never leaves the house makes you "home" all day

A person in HA followed three GPS trackers: the phone, a tablet and an old phone. With several GPS trackers,
the person takes the state of the one that **reported most recently**. The phone reported "away" at 08:32
and then stayed quiet; the tablet, still on the living-room table, sent a "home" fix at 14:12, 14:27,
15:08… and every time the person (and the house occupancy sensor built on it) flipped back to "home" while
nobody was there. When the phone did report "away" at 15:23, the tablet answered "home" one minute later.
Fix: only attach devices that travel with you. A tracker that stopped updating weeks ago is harmless (its
old fix never wins) but useless; check that its companion app still has background location.

Same day, a second false return: the occupancy template used living-room noise > 50 dB, excluding the
robot vacuum only while `cleaning`. Between passes the robot is `returning` to its dock (60 dB measured),
which the template did not exclude, and the dock emptying the dustbin is just as loud. The fix ignores noise while the robot is `cleaning`, `returning` or `paused`, or while the dock is doing anything other than `idle`.

That fix still leaked four days later. Two gaps:
- When the robot docks, it is `docked` with the dock still `idle` for about one second before the dock starts emptying the dustbin. The noise sensor only refreshes every ~6 minutes, so it still showed the 54 dB recorded during cleaning, and the template fired.
- The robot's one-second `error` state was not excluded either, which restarted the 20-minute `delay_off`.

Rule: an exclusion that filters a slowly sampled sensor must last at least as long as that sensor's refresh interval. Noise now counts only if neither the robot nor the dock has changed state for more than 12 minutes (two fresh samples):

```jinja
and as_timestamp(now()) - as_timestamp(states.vacuum.x.last_changed | default(0), 0) > 720
```

## A gas export labelled "kWh" that is really m³

The hourly gas profile downloaded from the supplier's customer portal says "Measure unit: kWh" in its
header, but the values are cubic metres: 5–7 per winter day, which matches burner hours × ~0.6 m³/h
(in kWh it would be ~11× more for a 150 m² house in December). The file also uses dd/mm/yyyy dates,
decimal commas and local time. The importer now refuses any file with an hourly value above 5, so a
real kWh export can't be summed as m³ by mistake.

## UniFi Network integration stuck in "setup error" after a controller update

All ~40 UniFi Network entities (gateway, access points, client count) went `unavailable` after a Home Assistant restart and stayed that way for a month, with no notification. A reload did not help. The traceback was:

```
hub.initialize -> self.api.sites[self.config.entry.unique_id] -> KeyError: '<old site id>'
```

The login worked: the controller simply no longer had a site with that ID. Listing `/proxy/network/api/self/sites` with the integration's own account showed the same `default` site, but its `_id` was now in UUID format instead of the old 24-hex ObjectId. HA keeps the site `_id` as the config entry's `unique_id`, so it was looking up a site that no longer existed.

Fix: stop HA, replace the config entry's `unique_id` in `.storage/core.config_entries` with the new `_id`, then start HA. Entity IDs are unchanged, so dashboards keep working, which deleting and re-adding the integration does not guarantee.

A UniFi account with the `readonly` role is enough for the sensors and trackers.

Lesson: an integration stuck in `setup_error` only shows on the Integrations page. Check it after every restart, or alert on it.
