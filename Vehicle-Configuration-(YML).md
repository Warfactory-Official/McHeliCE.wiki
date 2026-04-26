> Note: This page documents vehicle-specific YAML keys. Generic keys are in [Aircraft configuration (YML)](Aircraft-configuration-(YML)).

## VehicleFeatures

| Option Name | Type |
|---|---|
| `CanMove` | `Boolean` |
| `CanRotate` | `Boolean` |

**Example**

```yaml
VehicleFeatures:
  CanMove: true
  CanRotate: true
```

## Vehicle Components

Vehicle parser uses `Components.Vpart` (other component groups are ignored in vehicle-specific parser path).

### `Components.Vpart`

Each entry supports base drawn-part fields:

- `Pos` / `Position` (required)
- `Rot` / `Rotation`
- `PartName`

And vehicle part fields:

| Option Name | Type | Notes |
|---|---|---|
| `DrawFP` / `DrawFirstPerson` | `Boolean` | Render in first person. |
| `UnlockYaw` / `CanYaw` | `Boolean` | Enables yaw movement on this part. |
| `UnlockPitch` / `CanPitch` | `Boolean` | Enables pitch movement on this part. |
| `Type` | `Enum` | `NORMAL`, `ROTATES_WEAPON`, `RECOILS_WEAPON`, `TYPE_3`. |
| `RecoilBuff` | `Number` | Recoil animation multiplier. |
| `Children` | `List<Map>` | Recursive child vparts with same schema. |

**Example**

```yaml
Components:
  Vpart:
    - Position: [0.0, 1.2, 0.0]
      Rotation: [0.0, 0.0, 0.0]
      PartName: part0
      DrawFirstPerson: true
      CanYaw: true
      CanPitch: false
      Type: ROTATES_WEAPON
      RecoilBuff: 0.2
      Children:
        - Position: [0.0, 0.3, -0.8]
          Rotation: [0.0, 0.0, 0.0]
          PartName: child0
          Type: RECOILS_WEAPON
```
