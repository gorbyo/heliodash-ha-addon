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
3. Open the web UI (port 8080), set the panel password and add your devices
   in **Settings**.

## MQTT

While HelioDash's config names no broker, it connects to the broker that
Home Assistant offers, such as the Mosquitto add-on, with that add-on's
credentials. Nothing needs to be set. A broker named in **Settings → MQTT**
takes over.

## Connecting the inverter

- **USB to RS485 adapter** plugged into the Home Assistant host: use its
  path under `/dev/serial/by-id/` as the bus port.
- **Serial-to-Ethernet gateway or Solarman logger**: use `tcp://host:port`.
- **Bluetooth BMS**: the host's Bluetooth adapter is used through BlueZ.

## Data

The configuration, the panel password and the history are in the add-on's
`/data` and go into Home Assistant's backups. The add-on stops for the
backup, so that the history database is consistent.

## More

See the HelioDash documentation: https://github.com/gorbyo/heliodash
