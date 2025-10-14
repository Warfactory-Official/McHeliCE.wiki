# Global values

| Option Name          | Description                                                        | Type                | Range / Notes                                       |
| -------------------- | ------------------------------------------------------------------ | ------------------- | --------------------------------------------------- |
| DisplayName          | Name displayed in-game for the aircraft                            | String or Map       | If Map, key = language code, Special Keys: DEFAULT; sets name to the same string plain string would                         |
| Author               | Creator or author signature                                        | String              | Optional, currently used only in staging            |
| ItemID               | Legacy item ID for backward compatibility                          | Integer             | Positive integer                                    |
| Category             | Classification of the aircraft                                     | String or List<String> | Single string or list of strings; values are uppercased and trimmed |
| CanRide              | Determines whether the aircraft can be piloted                     | Boolean             | true / false                                        |
| RotorSpeed           | Base rotor speed of the aircraft                                   | Float               | Clamped -10,000 → 10,000, adjusted ±0.01            |
| TurretPosition       | XYZ coordinates for turret rotation center                         | Vector3d            | [X, Y, Z]; ideally X and Z should be 0              |
| GlobalUnmountPos     | Default XYZ coordinates for player dismounting                     | Vector3d            | [X, Y, Z]                                           |
| CreativeOnly         | Whether the aircraft is available only in creative mode            | Boolean             | true / false                                        |
| MaxFuel              | Maximum fuel capacity                                              | Float / Integer     | 0 → 100,000,000; Formula: MaxFuel / FuelConsumption |
| MaxHP                | Maximum health points                                              | Float / Integer     | 1 → 1,000,000,000                                   |
| Stealth              | Higher values make it harder for missiles to lock onto the vehicle | Float               | 0 → ∞ (minimum 1 depending on use)                  |
| FuelConsumption      | Rate of fuel consumption per unit time                             | Float               | 0 → 10,000                                          |
| FuelSupplyRange      | Maximum range to supply fuel to other vehicles                     | Float               | 0 → 1,000                                           |
| AmmoSupplyRange      | Maximum range to supply ammo to other vehicles                     | Float / Integer     | 0 → 1,000                                           |
| Regeneration         | Whether the aircraft regenerates health over time                  | Boolean             | true / false                                        |
| Invulnerable         | Whether the aircraft is immune to all damage                       | Boolean             | true / false                                        |
| RepairOtherVehicles  | Configuration for repairing nearby vehicles                        | Map<String, Number> | `range`: 0 → 1,000; `value`: 0 → 10,000,000         |
| ExplosionSizeByCrash | Explosion size caused by aircraft crash                            | Float / Integer     | 0  → 100                                            |
| ThrottleDownFactor   | Factor applied when throttling down                                | Float               | 0  → 10                                             |

**Example**
```yaml
DisplayName: "Falcon Fighter"
Author: "AircraftMods"
ItemID: 101
Category: ["FIGHTER", "JET"]
CanRide: true
RotorSpeed: 2500.0
TurretPosition: [0.0, 1.5, 0.0]
GlobalUnmountPos: [0.0, 0.0, -2.0]
CreativeOnly: false
MaxFuel: 50000
MaxHP: 800
Stealth: 2.5
FuelConsumption: 500.0
FuelSupplyRange: 300.0
AmmoSupplyRange: 150
Regeneration: true
Invulnerable: false
RepairOtherVehicles:
  range: 500.0
  value: 10000
ExplosionSizeByCrash: 150
ThrottleDownFactor: 15
```

# Sections

Sections are grouped variables, based on their category. For example, to set variables inside of the `Render` section, type `Render: `, and set whatever variables you desire

## Render

| Option Name              | Description                                                  | Type                      | Range / Notes                                       |
| ------------------------ | ------------------------------------------------------------ | ------------------------- | --------------------------------------------------- |
| Textures                 | List of extra texture resource names used by the aircraft;  By default, the PNG with the same name as the configuration file is used.         | List<String>              | Trimmed strings; order matters if multiple          |
| SmoothShading            | Enables or disables smooth shading on the aircraft model     | Boolean                   | true / false                                        |
| HideRiders               | Whether riders should be hidden when mounted on the aircraft | Boolean                   | true / false                                        |
| ModelWidth               | Width of the aircraft model for rendering                    | Float                     | Positive values; affects scaling                    |
| ModelHeight              | Height of the aircraft model for rendering                   | Float                     | Positive values; affects scaling                    |
| ModelPitch               | Default pitch rotation of the aircraft model                 | Float                     | Degrees; positive = nose up                         |
| ModelRoll                | Default roll rotation of the aircraft model                  | Float                     | Degrees; positive = clockwise from back             |
| ParticleScale            | Scaling factor for aircraft particles                        | Float                     | 0 → 50                                              |
| OneProbeScale            | Scale applied when using OneProbe mod (HUD overlay)          | Float                     | Positive values                                     |
| EnableSeaSurfaceParticle | Enables particle effects when flying over water              | Boolean                   | true / false                                        |
| SplashParticles          | List of splash particle configurations                       | List<Map<String, Object>> | Nested parsing required (see `parseParticleSplash`) |



### Splash Particles
| Option Name    | Description                                          | Type        | Range / Notes                               |
| -------------- | ---------------------------------------------------- | ----------- | ------------------------------------------- |
| Pos / Position | XYZ coordinates of the particle relative to aircraft | Vector3d    | [X, Y, Z]; required                         |
| Count          | Number of particles to spawn                         | Integer     | 1 → 100                                     |
| Size           | Visual size of each particle                         | Float       | Positive values                             |
| Accel          | Acceleration factor applied to particles             | Float       | Positive values; 1 = default                |
| Age            | Lifespan of the particle in ticks                    | Integer     | 1 → 100,000                                 |
| Motion         | Initial upward motion velocity (Y axis)              | Float       | Positive or negative; small default 0.01    |
| Gravity        | Gravity effect on the particle                       | Float       | Positive values cause downward acceleration |

**Example**
```yaml
Render:
  Textures:
    - "textures/falcon_base.png"
    - "textures/falcon_highlight.png"
  SmoothShading: true
  HideRiders: false
  ModelWidth: 2.0
  ModelHeight: 1.5
  ModelPitch: 5.0
  ModelRoll: 0.0
  ParticleScale: 10.0
  OneProbeScale: 1.0
  EnableSeaSurfaceParticle: true
  SplashParticles:
    - Pos: [0.5, 0.0, -1.0]
      Count: 5
      Size: 2.0
      Accel: 1.0
      Age: 50
      Motion: 0.02
      Gravity: 0.0
```

## AircraftFeatures  
| Option Name                        | Description                                             | Type          | Range / Notes                                                     |
| ---------------------------------- | ------------------------------------------------------- | ------------- | ----------------------------------------------------------------- |
| GunnerMode                         | Enables gunner control mode                             | Boolean       | true / false                                                      |
| InventorySize                      | Number of slots in the aircraft inventory               | Integer       | 0 → 54 (capped due to code limitations)                           |
| NightVision                        | Enables night vision for the pilot                      | Boolean       | true / false                                                      |
| EntityRadar                        | Enables entity radar functionality                      | Boolean       | true / false                                                      |
| CanReverse                         | Allows aircraft to move backward on ground              | Boolean       | true / false                                                      |
| CanRotateOnGround / CanRotOnGround | Allows rotation while on ground (not fully implemented) | Boolean       | true / false                                                      |
| ConcurrentGunner                   | Allows multiple gunners to operate simultaneously       | Boolean       | true / false                                                      |
| EjectionSeat                       | Enables pilot ejection seat functionality               | Boolean       | true / false                                                      |
| ThrottleUpDown                     | Rate of throttle change per input                       | Float         | 0 → 3                                                             |
| ThrottleUpDownEntity               | Rate of throttle change when controlling other entities | Float         | 0 → 100,000                                                       |
| Parachuting                        | Enables parachuting for entities or the aircraft        | Boolean / Map | true / false or map defining `Pos` [X,Y,Z] and `Interval` (ticks) |
| Flare                              | Flare system configuration                              | Map           | Placeholder – uses `parseFlare` for details                       |

### Flare

| Option Name     | Description                                 | Type                   | Range / Notes                                                                                                                                                                                                                                                                      |
| --------------- | ------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pos / Positions | XYZ coordinates where the flare is deployed | Vector3d               | [X, Y, Z]; required                                                                                                                                                                                                                                                                |
| Type / Types    | Type(s) of flare to deploy                  | String or List<String> | Accepts one or multiple strings. Valid values: `NONE`, `NORMAL`, `LARGE_AIRCRAFT`, `SIDE`, `FRONT`, `DOWN`, `SMOKE_LAUNCHER`. Defaults to `NONE` if omitted. Legacy integer mapping: `NONE=0`, `NORMAL=1`, `LARGE_AIRCRAFT=2`, `SIDE=3`, `FRONT=4`, `DOWN=5`, `SMOKE_LAUNCHER=10`. |

**Example**
```yaml
AircraftFeatures:
  GunnerMode: true
  InventorySize: 20
  NightVision: true
  EntityRadar: false
  CanReverse: true
  ConcurrentGunner: false
  EjectionSeat: true
  ThrottleUpDown: 2.0
  ThrottleUpDownEntity: 500.0
  Parachuting:
    Pos: [0.0, 2.0, 0.0]
    Interval: 100
  Flare:
    Positions: [0.0, 1.2, -0.5]
    Types:
      - NORMAL 
      - DOWN   
```
## PhysicalProperties

| Option Name             | Description                                                   | Type                        | Range / Notes                                     |
| ----------------------- | ------------------------------------------------------------- | --------------------------- | ------------------------------------------------- |
| Speed                   | Maximum speed of the aircraft                                  | Float                       | 0 → MaxSpeed                                      |
| CanFloat                | Whether the aircraft can float on water                        | Boolean                     | true / false                                      |
| FloatOffset             | Vertical offset applied when floating                          | Float                       | Negative = lower; positive = higher             |
| MotionFactor            | Multiplier applied to aircraft movement                        | Float                       | 0 → 1                                            |
| Gravity                 | Base gravity affecting aircraft                                 | Float                       | -50 → 50                                         |
| RotationSnapValue       | Maximum snapping applied to autopilot rotations                | Float                       | -5 → 5                                           |
| GravityInWater          | Gravity effect when in water                                    | Float                       | -50 → 50                                         |
| StepHeight              | Maximum step height the aircraft can traverse on ground        | Float                       | 0 → 1000                                         |
| CanRotOnGround          | Whether aircraft can rotate while on ground                    | Boolean                     | true / false                                      |
| CanMoveOnGround         | Whether aircraft can move along ground                         | Boolean                     | true / false                                      |
| OnGroundPitch           | Pitch applied to aircraft when on the ground                   | Float                       | -90 → 90                                         |
| PivotTurnThrottle       | Throttle factor when performing pivot turns                    | Float                       | 1 → ∞                                            |

### Mobility
| Option Name | Description                       | Type  | Range / Notes           |
| ----------- | --------------------------------- | ----- | --------------------- |
| Yaw         | Maximum yaw rotation              | Float | 0 → 100               |
| Pitch       | Maximum pitch rotation            | Float | 0 → 100               |
| Roll        | Maximum roll rotation             | Float | 0 → 100               |
| YawOnGround | Maximum yaw rotation on ground    | Float | 0 → 100               |

### GroundPitchFactors
| Option Name | Description                       | Type  | Range / Notes           |
| ----------- | --------------------------------- | ----- | --------------------- |
| Pitch       | Factor applied to pitch on ground | Float | 0 → 180               |
| Roll        | Factor applied to roll on ground  | Float | 0 → 180               |

### BodySize
| Option Name | Description                       | Type  | Range / Notes           |
| ----------- | --------------------------------- | ----- | --------------------- |
| Height      | Height of the aircraft body        | Float | 0.1 → 1000            |
| Width       | Width of the aircraft body         | Float | 0.1 → 1000            |

### RotationLimits
| Option Name | Description                           | Type                        | Range / Notes                           |
| ----------- | ------------------------------------- | --------------------------- | ------------------------------------- |
| Pitch.Min   | Minimum pitch rotation limit           | Float                       | 0 → MaxRotationPitch                   |
| Pitch.Max   | Maximum pitch rotation limit           | Float                       | 0 → MaxRotationPitch                   |
| Roll.Min    | Minimum roll rotation limit            | Float                       | 0 → MaxRotationRoll                    |
| Roll.Max    | Maximum roll rotation limit            | Float                       | 0 → MaxRotationRoll                    |

**Example**

```yaml
PhysicalProperties:
  Speed: 120.0
  CanFloat: true
  FloatOffset: -0.5
  MotionFactor: 1.0
  Gravity: 9.8
  RotationSnapValue: 2.5
  GravityInWater: 5.0
  StepHeight: 2.0
  CanRotOnGround: true
  CanMoveOnGround: true
  OnGroundPitch: 5.0
  PivotTurnThrottle: 1.2
  Mobility:
    Yaw: 45.0
    Pitch: 30.0
    Roll: 20.0
    YawOnGround: 15.0
  GroundPitchFactors:
    Pitch: 90.0
    Roll: 45.0
  BodySize:
    Height: 3.5
    Width: 2.0
  RotationLimits:
    Pitch:
      Min: -10.0
      Max: 45.0
    Roll:
      Min: -5.0
      Max: 30.0
```

## Armor

| Option Name            | Description                                              | Type   | Range / Notes                                |
| ---------------------- | -------------------------------------------------------- | ------ | -------------------------------------------- |
| ArmorDamageFactor       | Factor reducing incoming damage based on armor          | Float  | 0 → 10,000                                   |
| ArmorMinDamage          | Minimum damage applied when armor is considered         | Float  | 0 → 1,000,000                                |
| ArmorMaxDamage          | Maximum damage applied when armor is considered         | Float  | 0 → 1,000,000                                |
| DamageFactor            | Multiplier applied to all incoming damage               | Float  | 0 → 1                                        |
| SubmergedDamageHeight   | The vertical offset relative to the aircraft's position at which water (or similar fluid blocks) starts damaging the aircraft      | Float  | -1000 → 1000                                 |


**Example** 

```yaml
Armor:
  ArmorDamageFactor: 500.0
  ArmorMinDamage: 1000.0
  ArmorMaxDamage: 50000.0
  DamageFactor: 0.8
  SubmergedDamageHeight: -2.5
```

## UAV

| Option Name    | Description                                                                 | Type    | Range / Notes                                  |
| --------------- | --------------------------------------------------------------------------- | ------- | ---------------------------------------------- |
| IsUav           | Enables UAV behavior — makes the aircraft remote-controllable.              | Boolean | `true` / `false`                              |
| IsSmallUav      | Marks the aircraft as a small UAV (usually lighter, with reduced range).    | Boolean | `true` / `false`                              |
| IsNewUav        | Indicates use of the updated UAV control system (used by newer models).     | Boolean | `true` / `false`                              |
| IsTargetDrone   | Marks this UAV as a target drone (AI-controlled dummy target for training). | Boolean | `true` / `false`                              |

**Example**

```yaml
Uav:
  IsUav: true
  IsSmallUav: false
  IsNewUav: true
  IsTargetDrone: false
```

## Sound


| Option Name | Description                                                    | Type   | Range / Notes                       |
| ------------ | -------------------------------------------------------------- | ------ | ----------------------------------- |
| MoveSound    | The sound file name used for aircraft movement.                | String | Path relative to sound registry     |
| Volume / Vol | Controls overall playback volume of the movement sound.        | Float  | 0 → 10                              |
| Pitch        | Adjusts pitch (frequency) of the movement sound.               | Float  | 1 → 10                              |
| Range        | Maximum distance (in blocks) where the sound can be heard.     | Float  | 1 → 1000                            |

**Example**

```yaml
Sound:
  MoveSound: "bfiftytwo"
  Volume: 5.0
  Pitch: 1.2
  Range: 500.0
```

## BoundingBoxes

Defines the physical collision boxes and damage regions of an aircraft.  
Each entry describes one bounding box with position, size, and optional attributes.

| Option Name   | Description                                                                                         | Type    | Range / Notes                                                                 |
| -------------- | --------------------------------------------------------------------------------------------------- | ------- | ----------------------------------------------------------------------------- |
| Pos / Position | Center position of the bounding box relative to aircraft origin.                                   | Vector3d | Format: `[x, y, z]`                                                          |
| Size           | Size (width, height, depth) of the box.                                                             | Vector3d | Format: `[x, y, z]` — must be positive values                                |
| DamageFactor / DmgFact | Multiplier for damage applied when the box is hit.                                          | Float   | Default: `1.0`                                                               |
| Name           | Optional identifier for the bounding box (not required).                                            | String  | Example: `"engine_core"`                                                     |
| Type           | Defines the bounding box category.                                                                 | Enum    | Allowed: `DEFAULT`, `ENGINE`, `TURRET`                                       |

**Example**

```yaml
BoundingBoxes:
  - Pos: [0.0, 1.0, 0.0]
    Size: [1.0, 1.0, 2.0]
    DamageFactor: 0.8
    Type: ENGINE

  - Pos: [0.0, 2.5, -1.0]
    Size: [0.8, 0.8, 0.8]
    DmgFact: 1.2
    Type: TURRET

  - Pos: [0.0, 0.5, 0.0]
    Size: [1.5, 0.5, 1.5]
    Type: DEFAULT
```

## Camera

| Option Name       | Description                                                                 | Type        | Range / Notes                                        |
| ------------------ | --------------------------------------------------------------------------- | ------------ | ---------------------------------------------------- |
| ThirdPersonDist    | Distance from the aircraft when in third-person view                        | Float        | 4 → 100                                              |
| Zoom / CameraZoom  | Default camera zoom multiplier                                              | Float / Int  | 1 → 10                                               |
| DefaultFreeLook    | Whether freelook (independent camera rotation) is enabled by default        | Boolean      | `true` or `false`                                   |
| RotationSpeed      | How fast the camera rotates when freelook is active                         | Float        | 0 → 10,000                                           |
| Pos / Positions    | List of additional camera positions with custom coordinates and angles       | List<CameraPosition> | Each element is a map with per-position attributes   |

**Example**

```yaml
Camera:
  ThirdPersonDist: 12.5
  CameraZoom: 3
  DefaultFreeLook: true
  RotationSpeed: 5000.0
  Positions:
    - Pos: [0.0, 1.5, -3.0]
      Yaw: 0
      Pitch: -10
      Zoom: 2
    - Pos: [0.0, 0.8, 1.2]
      Yaw: 180
      Pitch: 5
      Zoom: 1
```

### Camera Positions

| Option Name        | Description                                                        | Type     | Range / Notes                                       |
| ------------------- | ------------------------------------------------------------------ | -------- | --------------------------------------------------- |
| Pos / Position      | Camera offset position from aircraft center                        | Vector3d  | `[x, y, z]` in model space                          |
| AlwaysCameraView    | If true, forces this camera to always render from this perspective  | Boolean  | Affects global camera handling                      |
| FixedRot            | If true, the camera rotation is fixed and ignores player input      | Boolean  |  Used for turret-linked cameras        |
| Yaw                 | Horizontal rotation offset (degrees)                               | Float    | -180 → 180                                          |
| Pitch               | Vertical rotation offset (degrees)                                 | Float    | -90 → 90                                            |

**Example**

```yaml
Camera:
  ThirdPersonDist: 10
  CameraZoom: 2
  DefaultFreeLook: false
  Positions:
    - Pos: [0.0, 1.5, -3.0]
      FixedRot: true
      Yaw: 0
      Pitch: -15
    - Pos: [0.0, 0.8, 1.2]
      FixedRot: false
      Yaw: 180
      Pitch: 5
      AlwaysCameraView: true
```


## Seats

> **IMPORTANT** Seat excusions and HUD assigment has been refined. HUDs are now directly reffering to the seat that you attach it to, oppose to being a separate list. Exclusions are now based around the ID in their respecive seciton.


| Option Name     | Description                                                                 | Type      | Range / Notes                                       |
| ---------------- | --------------------------------------------------------------------------- | --------- | --------------------------------------------------- |
| Pos / Position   | Seat offset from aircraft center                                            | Vector3d  | `[x, y, z]` offset from center                      |
| Gunner           | Marks this seat as a gunner seat                                            | Boolean   | Enables turret-style camera behavior                |
| SwitchGunner     | Allows switching to this seat from another gunner seat                      | Boolean   | Works only if both seats are `Gunner: true`         |
| FixRot           | Locks rotation (disables player rotation input)                             | Boolean   | Common for pilot seats                              |
| FixYaw           | Fixed yaw angle (degrees)                                                   | Float     | Optional if `FixRot` is true                        |
| FixPitch         | Fixed pitch angle (degrees)                                                 | Float     | Optional if `FixRot` is true                        |
| MinPitch         | Minimum allowed pitch angle (degrees)                                       | Float     | Default: -30                                        |
| MaxPitch         | Maximum allowed pitch angle (degrees)                                       | Float     | Default: 70                                         |
| RotSeat          | Allows seat to rotate along with camera direction                           | Boolean   | Default: false                                      |
| InvCamPos        | Inverts the local camera offset                                             | Boolean   | Useful when model axes differ                       |
| Hud              | Custom HUD to use for this seat                                             | String    | Name of registered HUD or `"none"`                  |
| Camera / Cam     | Custom camera definition for this seat                                      | Object    | See [Camera Positions](#camera-positions)           |
| ExcludeWith      | Prevents this seat from being occupied together with certain seats or racks | Object    | `{ Seats: [list], Racks: [list] }`                 |

---

**Example**

```yaml
Seats:
    # Seat 0
  - Pos: [0.0, 1.0, 0.0]
    Gunner: false
    FixRot: true
    FixYaw: 0
    FixPitch: 0
    Hud: "plane"
    Camera:
      Pos: [0.0, 0.8, 0.0]
      FixedRot: true
      Yaw: 0
      Pitch: 0

    #Seat 1
  - Pos: [0.0, 0.5, -2.0]
    Gunner: true
    SwitchGunner: true
    RotSeat: true
    MinPitch: -45
    MaxPitch: 80
    Hud: "plane_gnr"
    Camera:
      Pos: [0.0, 0.7, -1.8]
      FixedRot: false
      Yaw: 0
      Pitch: 0

    # Seat 2
  - Pos: [0.0, 0.5, -2.0]
    Gunner: true
    SwitchGunner: true
    RotSeat: true
    MinPitch: -45
    MaxPitch: 80
        # Hud defaults to none
    Camera:
      Pos: [0.0, 0.7, -1.8]
      FixedRot: false
      Yaw: 0
      Pitch: 0
    ExcludeWith:
      Seats: [1]        # Cannot be used simultaneously with seat  1
      Racks: [0, 2]     # Cannot be used simultaneously with rack 0 and 2
```

## Racks

| Option Name     | Description                                                                  | Type                 | Range / Notes                                                                  |
| ---------------- | --------------------------------------------------------------------------- | -------------------- | -----------------------------------------------------------------------------|
| Pos / Position   | The position of the seat rack relative to the aircraft model center         | Vector3d             | `[x, y, z]` — coordinates in model space                                     |
| Camera / Cam     | Defines the camera configuration when viewing from this rack                | Map<CameraPosition>  |   See [Camera Positions](#camera-positions)                                  |
| Names / Name     | Name(s) of entities this rack can hold or deploy                            | String / List<String> | Accepts a single string, list of strings, or string array                   |
| Range            | Deployment or interaction range of this rack                                | Float                | Usually in meters; defines reach or activation distance                      |
| OpenParaAlt      | Altitude threshold for automatically opening parachutes                     | Float                | Used for entities that eject at high altitude                                |
| Yaw              | Horizontal orientation of the rack                                          | Float                | -180 → 180 degrees                                                           |
| Pitch            | Vertical orientation of the rack                                            | Float                | -90 → 90 degrees                                                             |
| RotSeat          | Whether this rack’s seat/camera can rotate                                  | Boolean              | `true` or `false`                                                            |
| ExcludeWith      | Prevents mutual usage between specified seats/racks                         | Map<String, List<Integer>> | Supports keys `Seats` and `Racks`, listing indices to exclude          |

**Notes**
- Racks are indexed **after** seats.  
  For example, if there are 4 seats, the first rack index will start at **5**.  
- Exclusion lists can cross-reference between seats and racks to prevent overlap or simultaneous use.

**Example**

```yaml
Racks:
  - Pos: [0.0, 0.8, -2.0]
    Camera:
      Pos: [0.0, 1.2, -1.0]
      Yaw: 0
      Pitch: -10
      FixedRot: true
    Names: ["cargo"]
    Range: 15.0
    OpenParaAlt: 200.0
    Yaw: 0
    Pitch: -5
    RotSeat: false
    ExcludeWith:
      Seats: [1, 2]
      Racks: [1]
  - Pos: [0.5, 0.8, -2.0]
    Camera:
      Pos: [0.2, 1.1, -1.1]
      Yaw: 10
      Pitch: -8
    Name: "drone_bay"
    Range: 20.0
    OpenParaAlt: 300.0
    RotSeat: true
```
## Wheels

| Option Name       | Description                                                             | Type                   | Range / Notes                                                                 |
| ----------------- | ----------------------------------------------------------------------- | --------------------- | --------------------------------------------------------------------------- |
| Hitboxes           | Defines individual wheel positions and hitboxes                          | List<Map<String, Object>> | Each element describes a wheel with its position, size, and properties      |
| WheelRotation      | Rotation speed of wheels                                                 | Float                  | -10,000 → 10,000 (arbitrary units, typically per-tick rotation)            |
| TrackRotation      | Rotation speed of track rollers (if applicable)                          | Float                  | -10,000 → 10,000 (arbitrary units)                                         |

**Notes**
- `Hitboxes` are automatically sorted by `z` coordinate from front to back.
- Wheels define collision for wheels/tracks.

**Example**

```yaml
Wheels:
  Hitboxes:
    - Pos: [1.2, 0.0, 2.0]
      Size: [0.5, 0.3, 0.5]
    - Pos: [-1.2, 0.0, 2.0]
      Size: [0.5, 0.3, 0.5]
  WheelRotation: 360.0
  TrackRotation: 180.0
```

# Aircraft Components

## Common Part Fields

Every component extending `DrawnPart`(Every single one except wheel) supports these base options shared across all part types.
> Important: the old parsing system did not allow for setting custom part
> names. If you followed the old model group name schema, or are porting an
> existing model, you can leave it empty. Lists of parts are ordered
> sequentially as provided within the lisit.

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| Pos / Position | Position of the part relative to the aircraft model origin | Vector3d | `[x, y, z]` in model space (required) |
| Rot / Rotation | Rotation of the part around each axis | Vector3d | `[x, y, z]` in degrees |
| PartName | Unique model name or identifier | String | Defaults to `<parttype><index>` if not specified |

---

## Camera Components

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| YawSync | Syncs camera yaw with aircraft yaw | Boolean | Default: `true` |
| PitchSync | Syncs camera pitch with aircraft pitch | Boolean | Default: `false` |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  Camera:
    - Pos: [0.0, 1.0, -2.0]
      Rot: [0.0, 0.0, 0.0]
      PartName: "camera_tail"
      YawSync: true
      PitchSync: false
```

## Canopy

| Option Name | Description                                | Type    | Range / Notes               |
| ----------- | ------------------------------------------ | ------- | --------------------------- |
| MaxRotation | Maximum canopy rotation angle              | Float   | `-180 → 180` (default `90`) |
| IsSliding   | If true, canopy slides instead of rotating | Boolean | Default: `false`            |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
 Components:
   Canopy:
     - Pos: [0.0, 1.2, 0.5]
       Rot: [0.0, 0.0, 0.0]
       maxRotation: 110
       isSliding: true
```

## Hatch

| Option Name | Description                               | Type    | Range / Notes               |
| ----------- | ----------------------------------------- | ------- | --------------------------- |
| MaxRotation | Maximum hatch rotation angle              | Float   | `-180 → 180` (default `90`) |
| IsSliding   | If true, hatch slides instead of rotating | Boolean | Default: `false`            |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
 Components:
   Hatch:
     - Pos: [0.0, 0.8, 0.4]
       Rot: [0.0, 0.0, 0.0]
       maxRotation: 75
       isSliding: false
```

## Light Hatch

| Option Name | Description                                     | Type    | Range / Notes               |
| ----------- | ----------------------------------------------- | ------- | --------------------------- |
| MaxRotation | Maximum light hatch rotation angle              | Float   | `-180 → 180` (default `90`) |
| IsSliding   | If true, light hatch slides instead of rotating | Boolean | Default: `false`            |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  LightHatch:
    - Pos: [0.0, 1.0, 0.6]
      Rot: [0.0, 0.0, 0.0]
      maxRotation: 90
      isSliding: false
```

## Weapon Bay Components

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| WeaponName | Name of the weapon assigned to this bay | String | **Required** – must match a defined weapon name |
| MaxRotation | Maximum rotation angle of the bay door | Float | `-180 → 180` (default `90`) |
| IsSliding | Whether the bay door slides instead of rotating | Boolean | Default: `false` |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  WeaponBay:
    - Pos: [0.0, 0.5, -1.2]
      Rot: [0.0, 0.0, 0.0]
      WeaponName: missile
      MaxRotation: 120
      IsSliding: false
```

## Repelling Hooks

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| Pos / Position | Hook attachment position relative to the aircraft model | Vector3d | `[x, y, z]` in model space — **required** |
| Interval | Time interval between rope drops or hook deployments | Integer | Default: `0` (instant); higher = slower |
---

**Example**
```yaml
Components:
  RepelHook:
    - Pos: [0.0, -0.8, 1.2]
      Interval: 10
    - Pos: [0.5, -0.8, 1.2]
      Interval: 5
```

## Rotating Parts

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| Speed | Rotation speed of the part | Float | Degrees per tick (can be negative) |
| AlwaysRotate | Whether this part rotates continuously, regardless of state | Boolean | `true` or `false` |

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  Rotation:
    - Pos: [0.0, 0.5, 1.0]
      Rot: [0, 0, 0]
      Speed: 20
      AlwaysRotate: true
    - Pos: [0.0, 0.5, -1.0]
      Speed: -15
      AlwaysRotate: false
```

| Option Name    | Description                                                      | Type     | Range / Notes                     |
| -------------- | ---------------------------------------------------------------- | -------- | --------------------------------- |
| Direction      | Rotation direction multiplier                                    | Float    | Default `0`; positive = clockwise |
| Pivot          | Pivot point offset for steering wheel rotation                   | Vector3d | `[x, y, z]`; default `[0,0,0]`    |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
 Components:
   SteeringWheel:
     - Pos: [0.2, 1.0, 0.8]
       Direction: 1
       Pivot: [0.0, 0.0, 0.0]
     - Pos: [-0.2, 1.0, 0.8]
       Direction: -1
       Pivot: [0.0, 0.0, 0.0]
```


## Wheel

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| Direction | Wheel rotation direction and speed scaling | Float | `-1800 → 1800` |
| Pivot | Local pivot point for rotation | Vector3d | `[x, y, z]`; default `[0, 0, 0]` |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**
```yaml
Components:
  Wheel:
    - Position: [1.2, -0.5, 2.0]
      Rotation: [0, 1, 0]
      Direction: 1800
      Pivot: [0.0, 0.0, 0.0]
    - Position: [-1.2, -0.5, 2.0]
      Rotation: [0, 1, 0]
      Direction: -1800
      Pivot: [0.0, 0.0, 0.0]
```


## LandingGear

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| MaxRotation | Maximum rotation angle (normalized to ±2.0) | Float | `-180 → 180`; default `90` |
| IsReverse | Whether to invert the gear’s rotation | Boolean | default `false` |
| IsHatch | Whether the gear acts as a hatch (e.g. door covering landing gear) | Boolean | default `false` |
| ArticulatedRotation | Secondary rotation axis for multi-jointed gear | Vector3d | optional |
| MaxArticulatedRotation | Maximum rotation for the articulated joint (normalized) | Float | `-180 → 180`; default `90` |
| SlideVec | Sliding vector during gear extension/retraction | Vector3d | optional |

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**
```yaml
Components:
  LandingGear:
    - Position: [0.5, -1.2, 2.0]
      Rotation: [0, 0, 1]
      MaxRotation: 120
      IsReverse: true
    - Position: [1.3, -1.4, -1.8]
      Rotation: [1, 0, 0]
      MaxRotation: 90
      ArticulatedRotation: [0, 1, 0]
      MaxArticulatedRotation: 45
      SlideVec: [0.0, -0.3, 0.0]
```

## Weapon Component

| Option Name | Description | Type | Range / Notes |
|--------------|-------------|------|----------------|
| WeaponNames | Slash-separated weapon name list | String | `"mg1/mg2"`; defaults to `"unnamed"` |
| BarrelRot | Enables rotating barrels (e.g. Gatling) | Boolean | default `false` |
| IsMissile | Whether this weapon is a missile launcher | Boolean | default `false` |
| HideGM | Hide guided missile model while loaded | Boolean | default `false` |
| Yaw | Enables horizontal rotation | Boolean | default `false` |
| Pitch | Enables vertical rotation | Boolean | default `false` |
| RecoilBuf | Recoil translation buffer | Float | default `0.0` |
| Turret | Marks as a fully rotating turret | Boolean | default `false` |
| Children | Defines sub-barrels / sub-weapons | List<Map> | optional — see below |
---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

### Weapon Child Structure

| Child Option | Description | Type | Range / Notes |
|---------------|-------------|------|----------------|
| Position | Offset from parent weapon | Vector3d | `[x, y, z]` — **optional**, defaults to `[0,0,0]` |
| Rotation | Local rotation relative to parent | Vector3d | `[x, y, z]` |
| Yaw | Enables local yaw | Boolean | default `false` |
| Pitch | Enables local pitch | Boolean | default `false` |
| RecoilBuf | Recoil value for this child weapon | Float | default `0.0` |
---

 **Example**

```yaml
Components:
  Weapon:
    - Position: [0.2, 1.4, -2.1]
      Rotation: [0, 0, 0]
      WeaponNames: "m2_rws"
      BarrelRot: true
      Yaw: true
      Pitch: true
      Turret: false
      RecoilBuf: 0.25
      Children:
        - Position: [0.0, -0.1, 0.5]
          Rotation: [0, 0, 0]
          Yaw: false
          Pitch: true
          RecoilBuf: 0.05
        - Position: [0.0, 0.1, 0.5]
          Rotation: [0, 0, 0]
          RecoilBuf: 0.05
    - Position: [-0.8, 1.0, -3.2]
      WeaponNames: "mg7_62mm_mbt"
      Turret: true
      HideGM: true
```

## SearchLight 

| Option Name      | Description                                           | Type       | Range / Notes                                   |
|------------------|-------------------------------------------------------|-----------|-------------------------------------------------|
| ColorStart       | Start color of the light beam                        | Hex Color | Defaults to white `0xFFFFFF`                   |
| ColorEnd         | End color of the light beam                          | Hex Color | Defaults to white `0xFFFFFF`                   |
| Height           | Height of the light beam                             | Float     | Default `1.0`                                  |
| Width            | Width of the light beam                              | Float     | Default `1.0`                                  |
| Yaw              | Horizontal rotation offset                            | Float     | Degrees                                        |
| Pitch            | Vertical rotation offset                              | Float     | Degrees                                        |
| StRot            | Static rotation applied to the beam                  | Float     | Degrees                                        |
| FixedDirection   | If true, light points in a fixed direction          | Boolean   | Default `false`                                |
| Steering         | If true, light's angle is affected by steering         | Boolean   | Default `false`                                |

---

> Shares common parameters: Position/Pos, Rotation/Rot, PartName

**Example**

```yaml
Components:
  SearchLight:
    - Position: [0.5, 1.2, -2.0]
      ColorStart: "0xFFFFAA"
      ColorEnd: "0xFFAAFF"
      Height: 2.5
      Width: 1.0
      Yaw: 30
      Pitch: -15
      StRot: 0
      FixedDirection: true
      Steering: false
    - Position: [-0.5, 1.2, -2.0]
      ColorStart: "0xFFFFFF"
      ColorEnd: "0xFFFFFF"
      Height: 2.0
      Width: 1.0
      Yaw: -30
      Pitch: -10
      StRot: 5
      FixedDirection: false
      Steering: true
```

## TrackRoller

| Option Name   | Description                                 | Type       | Range / Notes                      |
|---------------|---------------------------------------------|-----------|-----------------------------------|
| Pos / Position | Position of the track roller on the model   | Vector3d  | `[x, y, z]` — **required**        |
| Rot / Rotation | Rotation offset of the roller               | Vector3d  | Defaults to `[0, 0, 0]` if omitted, impossible to set in original parser.|

---


**Example**

```yaml
Components:
  TrackRoller:
    - Position: [1.0, 0.2, -1.5]
    - Position: [-1.0, 0.2, -1.5]
      Rotation: [0.0, 0.0, 0.0]
```

## Throttle

| Option Name   | Description                                 | Type       | Range / Notes                      |
|---------------|---------------------------------------------|-----------|-----------------------------------|
| SlidePos      | Position offset for the slider animation    | Vector3d  | Defaults to `[0, 0, 0]`           |
| MaxAngle      | Maximum rotation/animation angle for the throttle | Float  | 0 → 360                           |

---

**Example**

```yaml
Components:
  Throttle:
    - Position: [0.5, 1.2, -0.3]
      Rotation: [0, 0, 0]
      SlidePos: [0.0, 0.5, 0.0]
      MaxAngle: 45.0
```

## CrawlerTrack Component


| Option Name     | Description                                                          | Type         | Range / Notes                                               |
|-----------------|----------------------------------------------------------------------|-------------|-------------------------------------------------------------|
| TrackList       | Ordered list of track coordinates (x, y pairs)                       | List<[Float, Float]> | Must contain at least 4 points; forms the track loop       |
| SegmentLength   | Distance between interpolated track segments                         | Float       | Defaults to `1.0`                                          |
| ZOffset         | Vertical offset of the track relative to the aircraft model          | Float       | Positive for one side, negative for the other              |
| IsReverse       | If true, the track coordinates are processed in reverse order       | Boolean     | Defaults to `false`                                         |

---

### Notes
- Each `TrackList` entry must be a 2-element list `[x, y]`.
- Tracks are automatically interpolated based on `SegmentLength`.
- Rotation for each segment (`r`) is computed internally to align the track correctly.
- CrawlerTrack inherits common DrawnPart fields like `PartName`.

---

**Example**

```yaml
Components:
  CrawlerTrack:
    - TrackList:
        - [0.0, 0.0]
        - [1.0, 0.0]
        - [1.0, 1.0]
        - [0.0, 1.0]
      SegmentLength: 0.5
      ZOffset: 0.3
      IsReverse: false
```
