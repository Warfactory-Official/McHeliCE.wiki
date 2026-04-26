> Note: This page documents helicopter-specific YAML keys. Generic keys are in [Aircraft configuration (YML)](Aircraft-configuration-(YML)).

## HeliFeatures

| Option Name | Type | Notes |
|---|---|---|
| `IsFoldableBlade` | `Boolean` | Enables folding-blade behavior. |

**Example**

```yaml
HeliFeatures:
  IsFoldableBlade: true
```

## Helicopter Components

### `Components.HeliRotor`

Each entry supports base drawn-part fields (`Pos/Position`, `Rot/Rotation`, `PartName`) and:

| Option Name | Type | Notes |
|---|---|---|
| `Count` / `BladeCount` | `Integer` | Number of blades in this rotor part. |
| `BladeRotation` / `BladeRot` | `Integer` | Initial blade angle offset. |
| `CanFold` | `Boolean` | Rotor can fold. |
| `OldRenderer` | `Boolean` | Enables old rotor render path. |

**Example**

```yaml
Components:
  HeliRotor:
    - Position: [0.0, 3.8, -0.91]
      Rotation: [0.0, 1.0, 0.0]
      BladeCount: 4
      BladeRot: 0
      CanFold: true
```
