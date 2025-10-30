> Note: These are helicopter-specific features. For generic features please refer to [Aircraft configuration](https://github.com/Warfactory-Offical/McHeliCE/wiki/Aircraft%20configuration%20(YML))
## HeliFeatures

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
  - Position: [0.0, 3.8, -0.91]
    Rotation: [0.0, 1.0, 0.0]
    BladeCount: 1
  - Position: [0.17, 3.0, -11.55]
    Rotation: [1.0, 0.0, 0.0]
    PartName: blade1
    BladeCount: 1
```