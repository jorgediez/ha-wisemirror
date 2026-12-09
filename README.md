# WiseMirror for Home Assistant

<!-- ha-marketplace:exclude-start -->

[![Marketplace](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/integrations/marketplace/)
[![Release](https://img.shields.io/github/v/release/jorgediez/ha-wisemirror)](https://github.com/jorgediez/ha-wisemirror/releases)
[![Validate](https://github.com/jorgediez/ha-wisemirror/actions/workflows/validate.yml/badge.svg)](https://github.com/jorgediez/ha-wisemirror/actions/workflows/validate.yml)
[![Tests](https://github.com/jorgediez/ha-wisemirror/actions/workflows/tests.yml/badge.svg)](https://github.com/jorgediez/ha-wisemirror/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<!-- ha-marketplace:exclude-end -->

Local control of the **weather-station display** built into smart bathroom mirrors that are managed
with the **WiseMirror** mobile app (sold under brands such as **Alasta**, **BYECOLD** or **GS Mirror**).

Local: Home Assistant talks to each mirror directly over UDP on your LAN, with no cloud account
and no internet connection needed. The mirror itself goes online for its weather forecast, for the
location it's set to; when Home Assistant sets that location, it rounds the coordinates to about
1 km first.

<img src="custom_components/wisemirror/brand/icon.png" alt="WiseMirror icon" width="96">

## Features

- **Automatic discovery** of mirrors on your network, or add one by IP address.
- **Indoor temperature and humidity** sensors from the mirror's built-in sensors.
- **Display brightness** (raw 0–100, below the app's Low/Medium/High presets) and **night brightness**.
- **Night mode** on/off with start and end times.
- **Clock and date** format (12/24-hour, day-month order), **temperature unit**, **two-day forecast**,
  **weather source**.
- **Weather location**, which can follow Home Assistant's home location if you turn that on.
- Detects **IP address changes** and finds the mirror again by its MAC address.
- **Diagnostics** download, with sensitive data (IP, MAC, location) redacted.
- English and Spanish translations.

Each mirror shows up in Home Assistant as a device with its controls, sensors and configuration:

<img src="https://raw.githubusercontent.com/jorgediez/ha-wisemirror/main/docs/images/ha-device-page.png" alt="WiseMirror device page in Home Assistant" width="600">

## Compatibility

| Brand | Model (as reported by the mirror) | Status |
|---|---|---|
| Alasta | `2M09`, firmware `V1.9.250215` | ✅ Tested |
| Unknown (set up with the WiseMirror app) | `8J12`, firmware `V4.6.230601` | ✅ Tested |
| BYECOLD, GS Mirror, and other mirrors set up with the WiseMirror app | `8J11`, `2K02`, `2M09` | ❔ Should work, not tested |

If your mirror is set up with the **WiseMirror** app, it very likely speaks the same protocol. Please
[report whether it works](https://github.com/jorgediez/ha-wisemirror/issues/new?template=device_report.yml),
including any partial results. Feedback is very welcome!

Some features depend on the hardware: on models that report no humidity reading, the humidity
entity is disabled by default (you can still enable it), and the key tone switch is disabled by
default because not all models support it.

## Prerequisites

- The mirror must **already be connected to your 2.4 GHz Wi-Fi**. This integration does not do the
  first-time Wi-Fi setup. Do that once with the official WiseMirror app
  ([iOS](https://apps.apple.com/us/app/wisemirror/id1397701137); on Android search the Play Store
  for "WiseMirror", package `com.smartteam.smartmirror`). After that the app isn't needed anymore.
- Home Assistant and the mirror must be on the **same network segment (L2/VLAN)**. Discovery uses
  a UDP broadcast to port `8000`, sent on each network interface Home Assistant is set to use
  (**Settings → System → Network**), and control uses UDP port `8001` on the mirror.
- A **DHCP reservation** for the mirror is recommended. If its IP changes anyway, the integration
  will find it again by its MAC address.
- Home Assistant **2025.1** or newer. The integration icon is shown from 2026.3 onwards.

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (recommended)

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=jorgediez&repository=ha-wisemirror&category=integration)

1. In Home Assistant, go to **Settings → Marketplace**, search for **WiseMirror** and open it, or
   use the button above.
2. Select **Install**. The setup opens once it's installed; if a restart is needed, Home Assistant
   offers one.

On Home Assistant releases before 2026.11, use HACS instead: search for **WiseMirror**, select
**Download**, then restart Home Assistant. The button above opens it there too.

### Manual

1. Download the [latest release](https://github.com/jorgediez/ha-wisemirror/releases) (or this
   repository) and copy `custom_components/wisemirror` to `<config>/custom_components/wisemirror`.
2. Restart Home Assistant.

<!-- ha-marketplace:exclude-end -->

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=wisemirror)

**Settings → Devices & services → Add integration → WiseMirror.**

The integration scans your network and lists the mirrors it finds. Pick one, or choose **Enter IP
address manually**. Repeat this for each mirror; each one becomes its own device.

If a mirror's IP address changes, the integration finds it again by its MAC address. To set the
address yourself, open the mirror under **Settings → Devices & services → WiseMirror**, then
**⋮ → Reconfigure**. An address that answers with a different mirror's MAC is refused.

### Options

Open **Configure** on any mirror:

| Option | Scope | Default | Description |
|---|---|---|---|
| Poll interval | This mirror | 60 s | How often the mirror is polled for changes made elsewhere (app, buttons). 10–3600 s. Each poll is just a few small UDP packets. |
| Follow Home Assistant's home location | This mirror | Off | Keeps the mirror's weather location in sync with Home Assistant's home location (Settings → System → General). While it's off, the integration never changes the location: the one picked in the WiseMirror app stays. |

## Entities

| Platform | Entity | Notes |
|---|---|---|
| Binary sensor | Connectivity | Online/offline. Stays available when the mirror is unreachable, so you can use it in automations. Diagnostic. |
| Sensor | Indoor temperature | °C from the mirror (HA converts it to your unit system). |
| Sensor | Indoor humidity | Disabled by default on models that report no humidity reading. |
| Sensor | Weather location | Diagnostic. |
| Sensor | IP address | Diagnostic, disabled by default. |
| Number | Display brightness | 0–100. |
| Number | Night brightness | 0–100, used while night mode is active. |
| Switch | Night mode | Enables the mirror's built-in night schedule. |
| Switch | Two-day weather | Shows a two-day forecast. |
| Switch | 24-hour clock | Configuration. |
| Switch | Day-month date order | Configuration. |
| Switch | Key tone | Configuration, disabled by default (not supported by all models). |
| Select | Temperature unit | Celsius / Fahrenheit, as shown on the mirror. |
| Select | Weather source | Auto, No1–No5, the same labels as in the app. |
| Time | Night mode start / end | The night-mode window. |

All other entities become *unavailable* while the mirror can't be reached. Every change is
confirmed by the mirror; if it doesn't acknowledge a command, you get an error in the UI.

## Actions

### `wisemirror.set_location`

Sets the weather location manually. Target one or more mirrors: by device, by any of their
entities, or by area, floor or label. From Home Assistant 2026.11, the target can also exclude
some of them.

```yaml
action: wisemirror.set_location
target:
  device_id: <your mirror device>
data:
  name: Madrid
  latitude: 40.4168
  longitude: -3.7038
```

The coordinates are rounded to 2 decimals (about 1 km) before they're sent: the mirror passes them
on to an online weather service.

If **Follow Home Assistant's home location** is on, a manual location will be overwritten the next
time Home Assistant starts or its home location changes. Turn the option off to manage the location
yourself.

## Tips

### Night mode vs. Home Assistant automations

The mirror's built-in night mode (the *Night mode* switch, start/end times and *Night brightness*)
runs on the mirror itself, with a single fixed window.

For more flexibility, **turn the mirror's night mode off** and drive *Display brightness* from
automations instead: based on sun elevation, presence, weekdays vs. weekends, and so on. Don't use
both at once; two schedulers would fight over the brightness.

```yaml
automation:
  - alias: Dim the mirror at night
    triggers:
      - trigger: sun
        event: sunset
    actions:
      - action: number.set_value
        target:
          entity_id: number.wisemirror_2m09_ceb8_display_brightness  # replace with your entity
        data:
          value: 5
```

## Troubleshooting

- **Mirror not discovered**: make sure Home Assistant is on the same VLAN/subnet as the mirror, that
  the interface on that network is enabled under **Settings → System → Network**, and that UDP
  broadcasts aren't filtered (some mesh/guest networks isolate clients). Try adding it by IP.
- **"Could not reach a mirror at that address"**: check the IP and that UDP ports `8000` and
  `8001` on the mirror are reachable from Home Assistant.
- **Debug logging**: add this to `configuration.yaml` and restart:

  ```yaml
  logger:
    logs:
      custom_components.wisemirror: debug
  ```

- **Diagnostics**: Settings → Devices & services → WiseMirror → ⋮ → *Download diagnostics*.
  Please attach it to bug reports.

## Removal

1. **Settings → Devices & services → WiseMirror**, then **⋮ → Delete** on each mirror.
2. If you installed it from the Marketplace, open **WiseMirror** there and select
   **⋮ → Uninstall**. With HACS, remove it there. Otherwise delete
   `<config>/custom_components/wisemirror`.
3. Restart Home Assistant.

The mirrors keep their current settings. The WiseMirror app can manage them again as before.

## How it works

The mirror listens on UDP. Home Assistant sends a broadcast probe to discover mirrors and read the
indoor temperature/humidity, and sends small framed commands to read and change settings. The
protocol was reverse-engineered from the WiseMirror app and is documented in
[docs/PROTOCOL.md](docs/PROTOCOL.md). A standalone command-line tool for experimenting is in
[scripts/wisemirror.py](scripts/wisemirror.py).

## Contributing

Issues and pull requests are welcome. Compatibility reports for other brands and models are
especially useful. See [CONTRIBUTING.md](CONTRIBUTING.md) for what makes a report actionable and
how to work on the code, including running the tests on any OS with Docker. Questions are welcome
in the [Home Assistant community thread](https://community.home-assistant.io/t/wisemirror-local-control-of-smart-bathroom-mirrors-alasta-byecold-gs-mirror/1027643).

## Disclaimer

This is an unofficial, community project. It is not affiliated with or endorsed by the makers of the
WiseMirror app, Alasta, BYECOLD, GS Mirror or any other brand. All trademarks belong to their respective
owners. Use at your own risk.

## License

[MIT](LICENSE) © 2026 Jorge Diez
