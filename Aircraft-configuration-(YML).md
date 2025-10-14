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
    # Seat 0 // Will default to pilot seat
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
