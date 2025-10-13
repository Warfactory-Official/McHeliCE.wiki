# Global values

| Option Name          | Description                                                        | Type                | Range / Notes                                       |
| -------------------- | ------------------------------------------------------------------ | ------------------- | --------------------------------------------------- |
| DisplayName          | Name displayed in-game for the aircraft                            | String or Map       | If Map, key = language code                         |
| Author               | Creator or author signature                                        | String              | Optional, currently used only in staging            |
| ItemID               | Legacy item ID for backward compatibility                          | Integer             | Positive integer                                    |
| Category             | Classification of the aircraft                                     | String or List<String> | Single string or list of strings; values are uppercased and trimmed |
| CanRide              | Determines whether the aircraft can be piloted                     | Boolean             | true / false                                        |
| RotorSpeed           | Base rotor speed of the aircraft                                   | Float               | Clamped -10,000 → 10,000, adjusted ±0.01            |
| TurretPosition       | XYZ coordinates for turret rotation center                         | List<Float>         | [X, Y, Z]; ideally X and Z should be 0              |
| GlobalUnmountPos     | Default XYZ coordinates for player dismounting                     | List<Float>         | [X, Y, Z]                                           |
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
| Pos / Position | XYZ coordinates of the particle relative to aircraft | List<Float> | [X, Y, Z]; required                         |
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
| Pos / Positions | XYZ coordinates where the flare is deployed | List<Float>            | [X, Y, Z]; required                                                                                                                                                                                                                                                                |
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