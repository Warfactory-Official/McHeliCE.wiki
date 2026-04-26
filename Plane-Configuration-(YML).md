> Note: This page documents plane-specific YAML keys. Generic keys are in [Aircraft configuration (YML)](Aircraft-configuration-(YML)).

## PlaneFeatures

| Option Name | Type | Notes |
|---|---|---|
| `VariableSweepWing` | `Boolean` | Enables variable sweep wing logic. |
| `SweepWingSpeed` | `Number` | Clamped to `0..5.0`. |
| `EnableVtol` | `Boolean` or `Map` | Boolean form works. Map form is currently not applied due parser bug (see note below). |
| `EnableAutoPilot` | `Boolean` | Enables autopilot capability. |

### `EnableVtol` map schema (intended)

The parser intends to accept:

| Option Name | Type |
|---|---|
| `IsDefault` | `Boolean` |
| `Yaw` | `Number` |
| `Pitch` | `Number` |

Current behavior in code: the nested map branch iterates the wrong map and does not apply these fields. Use boolean form for now.

**Example**

```yaml
PlaneFeatures:
  VariableSweepWing: true
  SweepWingSpeed: 10.0
  EnableVtol: true
  EnableAutoPilot: true
```

## Plane Components

All entries support base drawn-part fields (`Pos/Position`, `Rot/Rotation`, `PartName`).

### `Components.PlaneRotor`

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

| Option Name | Type | Notes |
|---|---|---|
| `MaxRotation` / `MaxRot` | `Number` | Clamped `-180..180`. |
| `Pylons` | `List<Map>` | Optional pylon list. |

Pylon entry keys:

| Option Name | Type |
|---|---|
| `MaxRotation` / `MaxRot` | `Number` |

### `Components.Nozzle`

No nozzle-specific keys beyond base drawn-part fields.

**Example**

```yaml
Components:
  PlaneRotor:
    - Position: [0.0, 1.5, 2.0]
      Rotation: [1.0, 0.0, 0.0]
      RotFactor: 90
      Blades:
        - Position: [0.0, 1.5, 2.0]
          Rotation: [0.0, 0.0, -1.0]
          BladeNum: 1
          BladeRot: 0
  Wing:
    - Position: [1.5, 2.5, -4.5]
      Rotation: [0.0, 1.0, 0.0]
      MaxRotation: 35
      Pylons:
        - Position: [6.6, 2.5, -7.1]
          Rotation: [0.0, -1.0, 0.0]
          MaxRotation: 35
  Nozzle:
    - Position: [0.0, 1.9, -8.4]
      Rotation: [-1.0, 0.0, 0.0]
```
