# HUD configuration (YML)

This page documents the YAML HUD DSL parsed by `HUDParser` for files in `hud/*.yml`.

HUD files are top-level lists of commands. Each command is a single map entry such as:

```yml
- Color: '0xff28d448'
- DrawString:
    Text:
      Fmt: '%3.0f'
      Vars: [HP_PER]
    Position: ['150', '97']
    Center: false
```

## Root structure

| Item | Type | Notes |
|---|---|---|
| `If` | `String` | Starts a conditional block. Must be paired with `Do`. |
| `Do` | `List` | Nested command list executed when `If` evaluates true. |
| `Exit` | `Boolean` or scalar | Stops HUD rendering early. Value is ignored. |
| `Color` | `String` | Color expression, usually hex like `0xff28d448`. |
| `DrawTexture` | `Map` | Draws a textured quad. |
| `DrawString` | `Map` | Draws a formatted string. |
| `CameraRot` / `CameraRotation` | `Map` | Draws the camera rotation indicator. |
| `DrawRect` / `DrawRectangle` | `Map` | Draws a filled rectangle. |
| `DrawLine` | `Map` | Draws a polyline. |
| `Call` | `String` | Includes another HUD by name. |
| `DrawRadar` | `Map` | Draws entity or enemy radar dots. |
| `DrawGraduation` | `Map` | Draws yaw or pitch graduations. |

Legacy TXT names from the old format are still understood by the compatibility loader, but new HUD files should use the YAML names above.

## Expressions and variables

Most numeric fields are parsed as expressions, not literals. You can use values such as:

- `altitude`
- `hp`
- `max_hp`
- `hp_rto`
- `throttle`
- `yaw`
- `pitch`
- `roll`
- `plyr_yaw`
- `plyr_pitch`
- `cam_zoom`
- `radar_rot`
- `have_radar`
- `low_fuel`
- `inventory`
- `gunner_mode`
- `vtol_stat`
- `free_look`
- `auto_pilot`
- `have_flare`
- `can_flare`
- `is_uav`
- `uav_fs`
- `stick_x`
- `stick_y`
- `speed`
- `fuel`
- `time`
- `test_mode`
- `center_x`
- `center_y`
- `width`
- `height`

`DrawString.Text.Vars` accepts these display variables:

- `NAME`
- `ALTITUDE`
- `DATE`
- `MC_THOR`
- `MC_TMIN`
- `MC_TSEC`
- `MAX_HP`
- `HP`
- `HP_PER`
- `POS_X`
- `POS_Y`
- `POS_Z`
- `MOTION_X`
- `MOTION_Y`
- `MOTION_Z`
- `INVENTORY`
- `WPN_NAME`
- `WPN_AMMO`
- `WPN_RM_AMMO`
- `RELOAD_PER`
- `RELOAD_SEC`
- `MORTAR_DIST`
- `MC_VER`
- `MOD_VER`
- `MOD_NAME`
- `YAW`
- `PITCH`
- `ROLL`
- `PLYR_YAW`
- `PLYR_PITCH`
- `TVM_POS_X`
- `TVM_POS_Y`
- `TVM_POS_Z`
- `TVM_DIFF`
- `CAM_ZOOM`
- `UAV_DIST`
- `KEY_GUI`
- `THROTTLE`

## `If` / `Do`

| Key | Type | Notes |
|---|---|---|
| `If` | `String` | Expression evaluated by the HUD expression engine. |
| `Do` | `List` | Commands to execute while the condition is true. |

Example:

```yml
- If: have_radar
  Do:
  - Color: '0xff28d448'
  - DrawRadar:
      Position: ['144', '21']
      Size: ['64', '64']
      Rotation: -plyr_yaw-180
      EntityRadar: true
```

## `DrawString`

| Key | Type | Notes |
|---|---|---|
| `Text` | `Map` | Contains format string and substitutions. |
| `Position` / `Pos` | `List<String>` | Two-element `[x, y]` coordinate pair. |
| `Center` | `Boolean` | Uses centered text rendering when true. |

`Text` keys:

| Key | Type | Notes |
|---|---|---|
| `Fmt` / `Format` | `String` | `printf`-style format string. |
| `Vars` / `Variables` | `List<String>` | Variable names inserted into the format string. |

## `DrawTexture`

| Key | Type | Notes |
|---|---|---|
| `Texture` / `Name` | `String` | Texture basename in `assets/mcheli/textures/gui/`. |
| `Position` / `Pos` | `List<String>` | `[x, y]` coordinate pair. |
| `Size` | `List<String>` | `[width, height]`. |
| `UVPos` | `List<String>` | `[u, v]` texture origin. |
| `UVSize` | `List<String>` | `[uWidth, vHeight]` texture size. |
| `Rotation` / `Rot` | `String` | Rotation in degrees. Defaults to `0`. |

## `DrawRect` / `DrawRectangle`

| Key | Type | Notes |
|---|---|---|
| `Position` / `Pos` | `List<String>` | `[x, y]` corner pair. |
| `Size` | `List<String>` | `[width, height]`. |

## `DrawLine`

| Key | Type | Notes |
|---|---|---|
| `Position` / `StartPos` / `Start` | `List<List<String>>` | List of `[x, y]` points. |
| `Striped` | `Boolean` | Enables stippled line rendering. |
| `Factor` / `Fac` | `String` | Stipple factor, only used when `Striped` is true. |
| `Pattern` / `Pat` | `String` | Stipple bit pattern, only used when `Striped` is true. |

At least one point pair is required. The parser flattens the list into a polyline.

## `DrawRadar`

| Key | Type | Notes |
|---|---|---|
| `EntityRadar` | `Boolean` | `true` for entity radar, `false` for enemy radar. |
| `Position` / `Pos` | `List<String>` | `[x, y]` coordinate pair. |
| `Size` | `List<String>` | `[width, height]`. |
| `Rotation` / `Rot` | `String` | Rotation expression. |

## `DrawGraduation`

| Key | Type | Notes |
|---|---|---|
| `Type` | `String` | One of `YAW`, `PITCH`, `PITCH_ROLL`, `PITCH_ROLL_ALT`. |
| `Position` / `Pos` | `List<String>` | `[x, y]` coordinate pair. |
| `Rotation` / `Rot` | `String` | Primary rotation expression. |
| `Roll` | `String` | Roll expression. |

`PITCH_ROLL_ALT` reuses the same internal pitch-roll renderer as `PITCH_ROLL`.

## `CameraRot` / `CameraRotation`

| Key | Type | Notes |
|---|---|---|
| `Position` / `Pos` | `List<String>` | `[x, y]` coordinate pair. |

## `Call`

| Key | Type | Notes |
|---|---|---|
| value | `String` | Name of another HUD file without extension. |

## Notes

- HUD textures are loaded from `assets/mcheli/textures/gui/<name>.png`.
- `DrawTexture` falls back to a `256x256` texture size if the resource size cannot be detected.
- Legacy TXT HUDs are still supported by the compatibility loader, but YAML is the preferred format for new content.
