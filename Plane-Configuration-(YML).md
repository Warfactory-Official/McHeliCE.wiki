> Note: These are plane-specific features. For generic features please refer to [Aircraft configuration](Aircraft%20configuration%20(YML))
# PlaneFeatures



| Option Name        | Description                                                   | Type                      | Range / Notes                                           |
| ------------------ | ------------------------------------------------------------- | ------------------------- | ------------------------------------------------------- |
| VariableSweepWing  | Enables variable sweep wings (movable wings)                  | Boolean                   | true / false                                            |
| SweepWingSpeed     | Speed factor controlling how quickly wings sweep              | Float                     | Minimum 5.0; higher = faster sweep                      |
| EnableVtol         | Enables vertical take-off and landing (VTOL) functionality    | Boolean / Map<String, Object> | Can be a simple `true/false` toggle or a nested config  |
| EnableAutoPilot    | Enables the aircraft’s automatic flight control system        | Boolean                   | true / false                                            |

---

### EnableVtol (Nested Configuration)

If `EnableVtol` is specified as a **map**, additional parameters can fine-tune VTOL behavior.

| Option Name | Description                                  | Type    | Range / Notes                          |
| ------------ | -------------------------------------------- | ------- | -------------------------------------- |
| IsDefault    | Whether VTOL mode is enabled by default      | Boolean | true / false                           |
| Yaw          | Yaw rotation scaling factor during VTOL      | Float   | Minimum 1.0                            |
| Pitch        | Pitch control scaling factor during VTOL     | Float   | 0.01 → 1.0                             |

---

**Example**

```yaml
PlaneFeatures:
  VariableSweepWing: true
  SweepWingSpeed: 10.0
  EnableVtol:
    IsDefault: true
    Yaw: 2.0
    Pitch: 0.8
  EnableAutoPilot: true
```
# Aircraft Components

## Common Part Fields

Every component extending `DrawnPart` (all except wheel) supports these shared base options.  
> **Note:** The legacy parser didn’t allow custom part names — existing models that follow the old group name schema can leave it empty.  
> Parts in lists are ordered sequentially as defined.

| Option Name     | Description                                      | Type     | Range / Notes                                   |
| ---------------- | ------------------------------------------------ | -------- | ----------------------------------------------- |
| Pos / Position   | Position of the part relative to aircraft origin | Vector3d | `[x, y, z]` in model space (required)           |
| Rot / Rotation   | Rotation of the part around each axis            | Vector3d | `[x, y, z]` in degrees                          |
| PartName         | Unique model name or identifier                  | String   | Defaults to `<parttype><index>` if not provided |

---

## PlaneRotor

Defines a rotating rotor component for aircraft, such as propellers or fans.  
Each rotor may contain multiple `Blades`, each with its own number and rotation offset.

| Option Name | Description                              | Type                      | Range / Notes                                 |
| ------------ | ---------------------------------------- | ------------------------- | --------------------------------------------- |
| RotFactor    | Rotation scaling factor for rotor speed  | Float                     | `-180 → 180`; divided by 90 internally        |
| Blades       | List of blade definitions (see below)    | List<Map<String, Object>> | Required for multi-blade rotors               |

### Blade
| Option Name | Description                          | Type    | Range / Notes                    |
| ------------ | ------------------------------------ | ------- | -------------------------------- |
| BladeNum     | Sequential index of the blade        | Integer | Default: 1                       |
| BladeRot     | Base rotation offset for this blade  | Integer | Degrees; positive = clockwise    |

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  PlaneRotor:
  - Position: [0.0, 1.527, 2.07]
    Rotation: [1.0, 0.0, 0.0]
    RotFactor: 90.0
    Blades:
    - Position: [0.0, 1.527, 2.07]
      Rotation: [0.0, 0.0, -1.0]
      BladeNum: 1
      BladeRot: 0
```
---
## Wing

Defines a wing part of the aircraft, optionally containing pylons for mounting weapons or external parts.

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

| Option Name | Description | Type | Range / Notes | Default |
|--------------|-------------|------|----------------|----------|
| MaxRotation / MaxRot | Maximum flap or wing rotation angle | Float | `-180 → 180` | `0` |
| Pylons | List of pylons attached to this wing | List<Map> | Each pylon defines an attachable sub-part | — |
---
### Pylon

| Option Name | Description | Type | Range / Notes | Default |
|--------------|-------------|------|----------------|----------|
| MaxRotation / MaxRot | Maximum rotation allowed for the pylon | Float | `-180 → 180` | `0` |

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
   Wing:
  - Position: [1.5, 2.5, -4.57]
    Rotation: [0.0, 1.0, 0.0]
    PartName: wing0
    MaxRotation: 35.0
    Pylons:
    - Position: [6.69, 2.5, -7.18]
      Rotation: [0.0, -1.0, 0.0]
      PartName: wing0_pylon0
      MaxRotation: 35.0
    - Position: [3.92, 2.5, -6.34]
      Rotation: [0.0, -1.0, 0.0]
      PartName: wing0_pylon1
      MaxRotation: 35.0
  - Position: [-1.5, 2.5, -4.57]
    Rotation: [0.0, -1.0, 0.0]
    PartName: wing1
    MaxRotation: 35.0
    Pylons:
    - Position: [-6.69, 2.5, -7.18]
      Rotation: [0.0, 1.0, 0.0]
      PartName: wing1_pylon0
      MaxRotation: 35.0
    - Position: [-3.92, 2.5, -6.34]
      Rotation: [0.0, 1.0, 0.0]
      PartName: wing1_pylon1
      MaxRotation: 35.0
```
---
## Nozzle

Nozzle does not have any extra variables
> Shares common parameters: Position/Pos, Rotation/Rot, PartName

```yaml
Components:
  Nozzle:
  - Position: [0.0, 1.92, -8.47]
    Rotation: [-1.0, 0.0, 0.0]
    PartName: nozzle0
```