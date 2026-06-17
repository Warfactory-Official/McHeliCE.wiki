Welcome to the McHeliCE wiki.
This wiki documents the CE content system and runtime configuration.

## Configuration docs index

- [Configuration](Configuration)
- [Aircraft configuration (YML)](Aircraft-configuration-(YML))
- [Helicopter configuration (YML)](Helicopter-Configuration-(YML))
- [Plane configuration (YML)](Plane-Configuration-(YML))
- [Tank configuration (YML)](Tank-Configuration-(YML))
- [Ship configuration (YML)](Ship-Configuration-(YML))
- [Vehicle configuration (YML)](Vehicle-Configuration-(YML))
- [Weapon configuration (YML)](Weapon-Configuration-(YML))
- [HUD configuration (YML)](HUD-Configuration-(YML))
- [Throwable configuration (YML)](Throwable-Configuration-(YML))

HBM/NTM compatibility fields are documented in [Weapon configuration (YML)](Weapon-Configuration-(YML)).

## Gameplay features

- [McHeli Wingman](McHeli-Wingman) — AI wingmen, UAV range extension, marker-based bases and autonomous flight missions (`/wingman`).

New CE weapon types — `laser`, `railgun` and `buckshot` — are documented under [Weapon types](Weapon-Configuration-(YML)#weapon-types), along with the proximity-fuse / AHEAD airburst keys.

## How do I add my own content?

Content can be added by putting your content in the `mcheli_addons` folder.

Folder structure must be: `<pack name>/assets/mcheli/` as root.
Use lowercase file and folder names only (no uppercase, no spaces, no non-ascii characters).

From there, typical folders are:

- `helicopters/`, `planes/`, `ships/`, `tanks/`, `vehicles/`, `throwable/`, `weapons/`, `hud/`
- `textures/`
- `models/`
- `sounds/` (`.ogg`)
- `lang/`
- `shaders/` (currently experimental/unusable)

Use YAML for new content. TXT remains only for backward compatibility.

## Content filename rules

Vehicle model/texture/config filenames must match by base name.

Example:

- `planes/f15.yaml`
- `textures/planes/f15.png`
- `models/planes/f15.obj` or `models/planes/f15.mqo`

Supported model formats: `OBJ`, `MQO`.
Recommended: OBJ.

## Convert TXT to YAML

Use:

```text
/mcheli dumpyaml
```

This exports parsed legacy content to `mcheli_yaml_dump` in the game directory.

## Model rigging notes

For animated parts, model groups must be prefixed with `$`.

Common names used by CE/TXT conventions:

- `$body`
- `$weapon<num>`
- `$wing<num>`
- `$blade<num>`
- `$lg<num>`
- `$canopy<num>`
- `$wheel<num>`
- `$wb<num>`
- `$nozzle<num>`
- `$track_roller<num>`
- `$crawler_track<num>`
- `$steering_wheel`
- `$wing<num>_pylon<num>`
- `$part<num>`
- `$light_hatch<num>`
- `$camera<num>`
- `$hatch<num>`
- `$throttle`
- `$rotpart<num>`
- `$rotor<num>`
- `$weapon<num>_<child>`

Part indexes start at `0`.
