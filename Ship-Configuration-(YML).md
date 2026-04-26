> Note: This page documents ship-specific YAML keys. Generic keys are in [Aircraft configuration (YML)](Aircraft-configuration-(YML)).

## ShipFeatures

| Option Name | Type | Notes |
|---|---|---|
| `VariableSweepWing` | `Boolean` | Enables wing sweep logic for ship implementation. |
| `SweepWingSpeed` | `Number` | Clamped to `0..5.0`. |
| `EnableVtol` | `Boolean` or `Map` | Boolean form works. Map form is currently not applied due parser bug (same as planes). |
| `EnableAutoPilot` | `Boolean` | Enables autopilot capability. |

## Ship Components

All entries support base drawn-part fields (`Pos/Position`, `Rot/Rotation`, `PartName`).

### `Components.ShipRotor`

| Option Name | Type | Notes |
|---|---|---|
| `RotFactor` | `Number` | Clamped `-180..180`, internally divided by `90`. |
| `Blades` | `List<Map>` | Optional blade list. |

Blade entry keys:

| Option Name | Type |
|---|---|
| `BladeNum` | `Integer` |
| `BladeRot` | `Integer` |

### `Components.Wing`

| Option Name | Type |
|---|---|
| `MaxRotation` / `MaxRot` | `Number` |
| `Pylons` | `List<Map>` |

Pylon entries accept:

- `MaxRotation` / `MaxRot`
- base drawn-part fields

### `Components.Nozzle`

No nozzle-specific keys beyond base drawn-part fields.
