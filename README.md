# KAJPLANS Sun Elevation Lighting Blueprint

Home Assistant automation blueprint for color-capable KAJPLANS lights, including Matter-over-Thread bulbs or lamps. It uses Home Assistant's built-in `sun.sun` entity to move the lights through sunrise, daytime, sunset, red night mode, and a 1:00 AM shutoff.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FNicroxio%2Fkajplans-sun-elevation-lighting-blueprint%2Fmain%2Fblueprints%2Fautomation%2Fkajplans%2Fsun_elevation_lighting.yaml)

## What it does

- Updates on Home Assistant startup, sunrise, sunset, the shutoff time, and every 5 minutes.
- Respects manual light changes so periodic updates do not immediately overwrite user/device actions.
- Fades in during the morning using warm orange sunrise tones.
- Holds a bright warm-white color during the day.
- Fades through orange/red sunset tones as the sun lowers.
- Uses a dim dark-red mode after sunset.
- Turns the lights off at the configured shutoff time, defaulting to `01:00:00`.

## Import

Click the button above, or import this URL from **Settings → Automations & scenes → Blueprints → Import Blueprint**:

```text
https://raw.githubusercontent.com/Nicroxio/kajplans-sun-elevation-lighting-blueprint/main/blueprints/automation/kajplans/sun_elevation_lighting.yaml
```

## Blueprint inputs

- **Lights**: one color-capable light entity, multiple entities, or a light group.
- **Night shutoff time**: defaults to `01:00:00`.
- **Transition seconds**: fade duration for each automatic update.
- **Manual action hold minutes**: defaults to `60`, which pauses automatic updates for one hour after a user/device changes a selected light. Automatic control resumes on the next periodic update after the hold expires. Set to `0` to hold indefinitely until the automation is run manually.
- **Sunrise fade start elevation**: defaults to `-6°`.
- **Horizon elevation**: defaults to `0°`.
- **Daytime elevation**: defaults to `10°`.
- **Brightness controls**: separate sliders for sunrise minimum, day brightness, night red start, and night red minimum.

## Requirements

- Home Assistant with a working `sun.sun` entity.
- Correct Home Assistant location settings.
- RGB/color-capable lights.

Matter over Thread is only the connectivity layer; the automation itself works with any Home Assistant light entity that supports RGB color and brightness.

## Manual install

Copy `blueprints/automation/kajplans/sun_elevation_lighting.yaml` into your Home Assistant config directory under the same path, then reload blueprints.
