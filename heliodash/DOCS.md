# HelioDash

HelioDash polls inverters, batteries (BMS) and meters over Modbus RTU,
Modbus TCP or Bluetooth, keeps their history and shows them in its own web
panel. Through MQTT Discovery its sensors and writable settings appear in
Home Assistant.

## Installation

1. Install the **Mosquitto broker** add-on and the **MQTT** integration, if
   they are not there yet. HelioDash works without them, but Home Assistant
   then gets no entities.
2. Install HelioDash from this repository and start it.
3. Open **HelioDash** in the sidebar and add your devices in **Settings**.

## Access

In the sidebar HelioDash uses Home Assistant's login: an administrator of
Home Assistant gets full access, any other user sees the panel as a guest,
without settings or controls. This needs Supervisor 2026.10.4 or later;
with an older one every user is a guest.

The panel is also on port 8080, for a phone or a browser outside Home
Assistant. There it asks for HelioDash's own password. An administrator
sets it from the sidebar, in **Settings → General**; until then port 8080
refuses logins. Turn the port off in the add-on's **Network** settings when
the sidebar is enough.

## MQTT

While HelioDash's config names no broker, it connects to the broker that
Home Assistant offers, such as the Mosquitto add-on, with that add-on's
credentials. Nothing needs to be set. A broker named in **Settings → MQTT and
Home Assistant** takes over.

## Dashboard

In **Settings → MQTT and Home Assistant** an administrator can create a
dashboard in Home Assistant, *Solar station*, with a view of the system and
of each device. HelioDash uses the entity IDs Home Assistant has, and keeps the dashboard up to date
while its panel is open. Changes made to it in Home Assistant are
overwritten: for a dashboard of your own, take a copy of it. Deleting it in
Home Assistant stops the updates.

## Connecting the inverter

- **USB to RS485 adapter** plugged into the Home Assistant host: use its
  path under `/dev/serial/by-id/` as the bus port.
- **Serial-to-Ethernet gateway or Solarman logger**: use `tcp://host:port`.
- **Bluetooth BMS**: the host's Bluetooth adapter is used through BlueZ.

## Data

The configuration (`config.yaml`), the panel passwords (`auth.json`), the
history (`history.db`) and profiles of your own (`profiles/`) are in the
add-on's folder: `/addon_configs/<slug>_heliodash/` in File editor, Samba
and VS Code. Restart the add-on after editing `config.yaml` by hand.

The Studio Code Server (VS Code) add-on shows only Home Assistant's own
`/config` in its file tree. Open the folder with **File → Open Folder →
`/addon_configs/`**, or from its terminal:

```
ls /addon_configs/
code /addon_configs/*_heliodash/config.yaml
```

The SSH add-ons see it at the same path. They go
into Home Assistant's backups; the add-on stops for the backup, so that the
history database is consistent. HelioDash can also save the settings, profiles
and history in one file and restore it, in **Settings → General → Backup**.

## More

See the HelioDash documentation: https://github.com/gorbyo/heliodash
