# HelioDash Home Assistant add-on

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fgorbyo%2Fheliodash-ha-addon)

Home Assistant add-on for [HelioDash](https://github.com/gorbyo/heliodash):
local solar monitoring and control for inverters, batteries and meters over
Modbus and Bluetooth, with MQTT Discovery.

Add this repository in **Settings → Add-ons → Add-on store → ⋮ →
Repositories**: `https://github.com/gorbyo/heliodash-ha-addon`, then install
**HelioDash**. See [DOCS.md](heliodash/DOCS.md).

Needs Home Assistant OS or Supervised on amd64 or aarch64. With Home
Assistant Container, run the HelioDash image with Docker instead.

## License

The files of this repository are under Apache-2.0, see [LICENSE](LICENSE).
HelioDash itself, which the add-on runs as a ready image, has its own
license. Releases up to 0.13.3 are under Apache-2.0. Later ones are under
[AGPL-3.0-only](https://github.com/gorbyo/heliodash/blob/main/LICENSE) or a
separate
[commercial license](https://github.com/gorbyo/heliodash/blob/main/COMMERCIAL.md).
