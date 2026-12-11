# govee2mqtt-fixed

Fork of [wez/govee2mqtt](https://github.com/wez/govee2mqtt) with fixes that are not yet part of an upstream release. Available as a Home Assistant add-on (`govee2mqtt_fixed`) and as the container image `ghcr.io/crazyfl3x/govee2mqtt-fixed` (amd64, arm64).

## What is fixed?

**Problem:** Since 2026-12-10 the Govee Platform API returns `"msg": null` (and sometimes no `code`) for group devices (`GeneralGroup`, `SameModeGroup`) in the scenes endpoint (`/router/api/v1/device/scenes`). The `GetDeviceScenesResponse` parser expected a string and failed with `invalid type: null, expected a string`. The bridge then exited during Home Assistant registration with `FATAL: hass integration will not function`, and every Govee entity in Home Assistant became `unavailable`. Deleting groups in the Govee app did not help, because the cloud kept returning stale groups. Upstream issues: #763, #766, #770, #771.

**Fix:**
- `msg` and `code` are now optional in `GetDeviceScenesResponse` and the other Platform API responses (upstream PR #764). A new test covers `msg: null` and a missing `code`.
- If a group's DIY scene list returns an error (HTTP 400, "scene not supported"), its regular scenes are kept (upstream PR #768).
- Result: a single broken group device no longer aborts registration, and all other devices are created normally.

The code is otherwise identical to upstream (base `2026.03.25-ab9deb66`). Once upstream publishes a release containing the fix, switch back to the official add-on.

---

# Govee to MQTT bridge for Home Assistant

This repo provides a `govee` executable whose primary purpose is to act
as a bridge between [Govee](https://govee.com) devices and Home Assistant,
via the [Home Assistant MQTT Integration](https://www.home-assistant.io/integrations/mqtt/).

## Features

* Robust LAN-first design. Not all of Govee's devices support LAN control,
  but for those that do, you'll have the lowest latency and ability to
  control them even when your primary internet connection is offline.
* Support for per-device modes and scenes.
* Support for the undocumented AWS IoT interface to your devices, provides
  low latency status updates.
* Support for the new [Platform
  API](https://developer.govee.com/reference/get-you-devices) in case the AWS
  IoT or LAN control is unavailable.

|Feature|Requires|Notes|
|-------|--------|-------------|
|DIY Scenes|API Key|Find in the list of Effects for the light in Home Assistant|
|Music Modes|API Key|Find in the list of Effects for the light in Home Assistant|
|Tap-to-Run / One Click Scene|IoT|Find in the overall list of Scenes in Home Assistant, as well as under the `Govee to MQTT` device|
|Live Device Status Updates|LAN and/or IoT|Devices typically report most changes within a couple of seconds.|
|Segment Color|API Key|Find the `Segment 00X` light entities associated with your main light device in Home Assistant|

* `API Key` means that you have [applied for a key from Govee](https://developer.govee.com/reference/apply-you-govee-api-key)
  and have configured it for use in govee2mqtt
* `IoT` means that you have configured your Govee account email and password for
  use in govee2mqtt, which will then attempt to use the
  *undocumented and likely unsupported* AWS MQTT-based IoT service
* `LAN` means that you have enabled the [Govee LAN API](https://app-h5.govee.com/user-manual/wlan-guide)
  on supported devices and that the LAN API protocol is functional on your network

## Usage

* [Installing the HASS Add-On](docs/ADDON.md) - for HAOS and Supervised HASS users
* [Running it in Docker](docs/DOCKER.md)
* [Configuration](docs/CONFIG.md)

## Have a question?

* [Is my device supported?](docs/SKUS.md)
* [Check out the FAQ](docs/FAQ.md)

## Want to show your support or gratitude?

It takes significant effort to build, maintain and support users of software
like this. If you can spare something to say thanks, it is appreciated!

* [Sponsor me on Github](https://github.com/sponsors/wez)
* [Sponsor me on Patreon](https://patreon.com/WezFurlong)
* [Sponsor me on Ko-Fi](https://ko-fi.com/wezfurlong)
* [Sponsor me via liberapay](https://liberapay.com/wez)

## Credits

This work is based on my earlier work with [Govee LAN
Control](https://github.com/wez/govee-lan-hass/).

The AWS IoT support was made possible by the work of @bwp91 in
[homebridge-govee](https://github.com/bwp91/homebridge-govee/).

