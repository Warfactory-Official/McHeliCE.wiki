## Heli Features

| Option Name      | Description                                               | Type    | Range / Notes | Default |
|------------------|-----------------------------------------------------------|---------|----------------|----------|
| IsFoldableBlade  | Enables folding rotor blades for compact storage or transport | Boolean | `true` / `false` | `false` |



**Example**

```yaml
HeliFeatures:
  IsFoldableBlade: true
```
---
# Plane Components
### Common Part Fields

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| Pos / Position | Position of the part relative to the aircraft model origin | Vector3d | `[x, y, z]` (required) |
| Rot / Rotation | Rotation of the part around each axis | Vector3d | `[x, y, z]` in degrees |
| PartName | Unique model name or identifier | String | Defaults to `<parttype><index>` if omitted |



### HeliRotor

| Option Name | Description | Type | Range / Notes | Default |
|--------------|-------------|------|----------------|----------|
| Count / BladeCount | Number of blades attached to the rotor | Integer | `1 → 32` | `1` |
| BladeRotation / BladeRot | Initial angular offset of the blades | Integer | `0 → 360` | `0` |
| CanFold | Enables folding animation for the rotor blades | Boolean | `true` / `false` | `false` |
| OldRenderer | Uses the legacy rendering method for the rotor | Boolean | `true` / `false` | `false` |

```yaml
Components:
  HeliRotor:
    - Pos: [0.0, 2.5, 0.0]
      Rot: [0.0, 0.0, 0.0]
      PartName: "main_rotor"
      Count: 4
      BladeRotation: 90
      CanFold: true
      OldRenderer: false

    - Pos: [0.0, 1.5, -5.5]
      Rot: [0.0, 180.0, 0.0]
      PartName: "tail_rotor"
      BladeCount: 2
      BladeRot: 0
      CanFold: false
      OldRenderer: true
```