# Aircraft configuration (YML)

This page documents keys parsed by `YamlParser` for aircraft-family content (`helicopters`, `planes`, `ships`, `tanks`, `vehicles`).

> Type-specific sections (`HeliFeatures`, `PlaneFeatures`, `ShipFeatures`, `TankFeatures`, `VehicleFeatures`) are documented on dedicated pages.

## Root keys

| Key | Type | Notes |
|---|---|---|
| `DisplayName` | `String` or `Map<String,String>` | Map supports `DEFAULT` + language keys. |
| `Author` | `String` | Metadata only. |
| `ItemID` | `Integer` | Legacy compatibility field. |
| `Category` | `String` or `List<String>` | List values are uppercased and comma-joined. |
| `CanRide` | `Boolean` | Pilot mount availability. |
| `Regeneration` | `Boolean` | Enables regen behavior. |
| `CreativeOnly` | `Boolean` | Creative-only availability flag. |
| `Invulnerable` | `Boolean` | Makes vehicle invulnerable. |
| `Recepie` | `Map` | Typo is intentional in parser (`Recepie`, not `Recipe`). |
| `RotorSpeed` | `Number` | Clamped to `-10000..10000` then adjusted by ±`0.01`. |
| `TurretPosition` | `Vec3` | `[x,y,z]`. |
| `GlobalUnmountPos` | `Vec3` | Default dismount point. |
| `MaxFuel` | `Number` | Clamped to `0..100000000`. |
| `FuelType` | `String` or `Map<String,Number>` | Single fluid or weighted fluid map. |
| `FuelConsumption` | `Number` | Clamped to `0..10000`. |
| `FuelSupplyRange` / `FuelSupply` | `Number` or `Map` | Alias supported. |
| `AmmoSupplyRange` | `Number` | Clamped to `0..1000`. |
| `RepairOtherVehicles` | `Map` | `Range`, `Value`. |
| `MaxHP` | `Number` | Clamped to `1..1000000000`. |
| `Stealth` | `Number` | Clamped to `0..1`. |
| `RadarType` | `Enum` | `MODERN_AA`, `EARLY_AA`, `MODERN_AS`, `EARLY_AS`. |
| `RWRType` | `Enum` | `FOUR_WAY`, `ALL_WAY_EARLY`, `DIGITAL`. |
| `NameOnModernAARadar` | `String` | Radar display name override. |
| `NameOnEarlyAARadar` | `String` | Radar display name override. |
| `NameOnModernASRadar` | `String` | Radar display name override. |
| `NameOnEarlyASRadar` | `String` | Radar display name override. |
| `ExplosionSizeByCrash` | `Number` | Clamped to `0..100`. |
| `ThrottleDownFactor` | `Number` | Clamped to `0..10`. |
| `Weapons` | `List<Map>` | Weapon hardpoint declarations (see below). |
| `PhysicalProperties` | `Map` | Flight/ground physics (see below). |
| `Render` | `Map` | Rendering options (see below). |
| `Armor` | `Map` | Damage/armor multipliers (see below). |
| `Camera` | `Map` | Global camera settings (see below). |
| `AircraftFeatures` | `Map` | Generic aircraft features (see below). |
| `Seats` | `List<Map>` | Seat declarations (see below). |
| `Racks` | `List<Map>` | Seat-rack declarations (see below). |
| `RideRack` | `Map<String,Integer>` | External entity -> rack mapping. |
| `Wheels` | `Map` | Wheel hitboxes + wheel/track rotation factors. |
| `BoundingBoxes` | `List<Map>` | Additional rotatable hitboxes. |
| `Components` | `Map<String,List<Map>>` | Drawn parts/components (see below). |
| `Sound` | `Map` | Movement sound settings. |
| `Uav` | `Map` | UAV flags. |

Ignored at generic root parse stage (handled per vehicle type):

- `PlaneFeatures`
- `ShipFeatures`
- `HeliFeatures`
- `TankFeatures`
- `VehicleFeatures`
- `HUDType`
- `WeaponGroupType`

## `Recepie`

| Key | Type |
|---|---|
| `isShaped` | `Boolean` |
| `Pattern` | `List<String>` |

## `FuelSupplyRange` / `FuelSupply`

Number form:

```yaml
FuelSupplyRange: 300
```

Map form:

| Key | Type |
|---|---|
| `Infinite` | `Boolean` |
| `Range` | `Number` |
| `Type` | `String` |

## `RepairOtherVehicles`

| Key | Type |
|---|---|
| `Range` | `Number` |
| `Value` | `Number` |

## `Weapons` (hardpoint list)

Each entry:

| Key | Type | Notes |
|---|---|---|
| `Type` / `WeaponType` | `String` | Must exist in weapon registry. |
| `Pos` / `Position` | `Vec3` | Required. |
| `Yaw` | `Number` | |
| `Pitch` | `Number` | |
| `CanUsePilot` | `Boolean` | Forced true when `SeatID <= 0`. |
| `SeatID` | `Integer` | 1-based in YAML, converted to 0-based internally. |
| `DefaultYaw` | `Number` | Wrapped degrees. |
| `MinYaw` | `Number` | |
| `MaxYaw` | `Number` | |
| `MinPitch` | `Number` | |
| `MaxPitch` | `Number` | |
| `Turret` | `Boolean` | |

## `PhysicalProperties`

Top-level keys:

| Key | Type | Notes |
|---|---|---|
| `Speed` | `Number` | Clamped to vehicle-specific max speed. |
| `CanFloat` | `Boolean` | |
| `FloatOffset` | `Number` | Internally stored as negated value. |
| `MotionFactor` | `Number` | Clamped to `0..1`. |
| `Gravity` | `Number` | Clamped to `-50..50`. |
| `RotationSnapValue` | `Number` | Clamped to `-5..5`. |
| `GravityInWater` | `Number` | Clamped to `-50..50`. |
| `StepHeight` | `Number` | Clamped to `0..1000`. |
| `CanRotOnGround` | `Boolean` | |
| `CanMoveOnGround` | `Boolean` | |
| `OnGroundPitch` | `Number` | Clamped to `-90..90`, then negated internally. |
| `PivotTurnThrottle` | `Number` | Min clamp `1`. |
| `Mobility` | `Map` | `Yaw`, `Pitch`, `Roll`, `YawOnGround`. |
| `GroundPitchFactors` | `Map` | `Pitch`, `Roll` (`0..180`). |
| `BodySize` | `Map` | `Height`, `Width` (`0.1..1000`). |
| `RotationLimits` | `Map` | Enables rotation limit for this aircraft. |

### `RotationLimits`

```yaml
RotationLimits:
  Pitch:
    Min: -10
    Max: 45
  Roll:
    Min: -30
    Max: 30
```

## `Render`

| Key | Type | Notes |
|---|---|---|
| `Textures` | `List<String>` | Extra texture names. |
| `SmoothShading` | `Boolean` | |
| `HideRiders` | `Boolean` | |
| `ModelWidth` | `Number` | |
| `ModelHeight` | `Number` | |
| `ModelPitch` | `Number` | |
| `ModelRoll` | `Number` | |
| `ParticleScale` | `Number` | Clamped to `0..50`. |
| `OneProbeScale` | `Number` | |
| `EnableSeaSurfaceParticle` | `Boolean` | |
| `SplashParticles` | `List<Map>` | See below. |

### `SplashParticles` entries

| Key | Type |
|---|---|
| `Pos` / `Position` | `Vec3` (required) |
| `Count` | `Integer` (`1..100`) |
| `Size` | `Number` |
| `Accel` / `Acceleration` | `Number` |
| `Age` | `Integer` (`1..100000`) |
| `Motion` | `Number` |
| `Gravity` | `Number` |

## `Armor`

| Key | Type |
|---|---|
| `ArmorDamageFactor` | `Number` |
| `ArmorMinDamage` | `Number` |
| `ArmorMaxDamage` | `Number` |
| `DamageFactor` | `Number` (`0..1`) |
| `SubmergedDamageHeight` | `Number` (`-1000..1000`) |

## `Camera` (global)

| Key | Type | Notes |
|---|---|---|
| `ThirdPersonDist` | `Number` | Clamped to `4..100`. |
| `Zoom` / `CameraZoom` | `Number` | Clamped to `1..10`. |
| `DefaultFreeLook` | `Boolean` | |
| `RotationSpeed` | `Number` | Clamped to `0..10000`. |
| `AlwaysCameraView` | `Boolean` | |
| `Pos` / `Positons` | `List<Map>` | Alias typo `Positons` is accepted. |

Each `Pos` entry:

| Key | Type |
|---|---|
| `Pos` / `Position` | `Vec3` |
| `FixedRot` | `Boolean` |
| `Yaw` | `Number` |
| `Pitch` | `Number` |

## `AircraftFeatures`

| Key | Type | Notes |
|---|---|---|
| `GunnerMode` | `Boolean` | |
| `InventorySize` | `Integer` | Clamped to `0..32767`. |
| `NightVision` | `Boolean` | |
| `EntityRadar` | `Boolean` | |
| `CanReverse` | `Boolean` | |
| `CanRotateOnGround` / `CanRotOnGround` | `Boolean` | |
| `ConcurrentGunner` | `Boolean` | |
| `EjectionSeat` | `Boolean` | |
| `ThrottleUpDown` | `Number` | Clamped to `0..3`. |
| `ThrottleUpDownEntity` | `Number` | Clamped to `0..100000`. |
| `Parachuting` | `Boolean` or `Map` | See below. |
| `Flare` | `Map` | See below. |

### `Parachuting`

Boolean form:

```yaml
Parachuting: true
```

Map form:

| Key | Type |
|---|---|
| `Pos` / `Position` | `Vec3` |
| `Interval` | `Integer` |

### `Flare`

| Key | Type | Notes |
|---|---|---|
| `Pos` / `Positions` | `Vec3` | |
| `Type` / `Types` | `String` or `List<String>` | Valid: `NONE`, `NORMAL`, `LARGE_AIRCRAFT`, `SIDE`, `FRONT`, `DOWN`, `SMOKE_LAUNCHER`. |

## `Seats`

Each seat entry:

| Key | Type | Notes |
|---|---|---|
| `Pos` / `Position` | `Vec3` | Required. |
| `UnmountPos` | `Vec3` | |
| `Gunner` | `Boolean` | |
| `SwitchGunner` | `Boolean` | |
| `FixRot` | `Boolean` | |
| `FixYaw` | `Number` | |
| `FixPitch` | `Number` | |
| `MinPitch` | `Number` | |
| `MaxPitch` | `Number` | |
| `RotSeat` | `Boolean` | |
| `InvCamPos` | `Boolean` | |
| `Hud` | `String` | HUD id. |
| `Camera` / `Cam` | `Map` | Camera position block. |
| `ExcludeWith` | `Map` | `Seats` and/or `Racks` arrays (1-based in YAML). |

## `Racks`

Each rack entry:

| Key | Type | Notes |
|---|---|---|
| `Pos` / `Position` | `Vec3` | Required. |
| `UnmountPos` | `Vec3` | |
| `Camera` / `Cam` | `Map` | Required. |
| `Names` / `Name` | `String` or `List<String>` | Allowed entity names. |
| `Range` | `Number` | |
| `OpenParaAlt` | `Number` | |
| `Yaw` | `Number` | |
| `Pitch` | `Number` | |
| `RotSeat` | `Boolean` | |
| `ExcludeWith` | `Map` | `Seats` and/or `Racks` arrays (1-based in YAML). |

## `RideRack`

Simple map of external entity id to rack id:

```yaml
RideRack:
  mcheli:some_vehicle: 1
```

Rack IDs must be non-negative.

## `Wheels`

| Key | Type |
|---|---|
| `Hitboxes` | `List<Map>` (`Pos`/`Position`, `Scale`) |
| `WheelRotation` | `Number` |
| `TrackRotation` | `Number` |

## `BoundingBoxes`

Each extra box entry:

| Key | Type | Notes |
|---|---|---|
| `Pos` / `Position` | `Vec3` | Required. |
| `Size` | `Vec3` | Required. |
| `DamageFactor` / `DmgFact` | `Number` | |
| `Type` | `Enum` | `DEFAULT`, `ENGINE`, `TURRET`. |
| `Name` | `String` | Currently ignored by parser due implementation bug. |

## `Sound`

| Key | Type |
|---|---|
| `MoveSound` | `String` or `Map` (sound registry format) |
| `Volume` / `Vol` | `Number` (`0..10`) |
| `Pitch` | `Number` (`1..10`) |
| `Range` | `Number` (`1..1000`) |

## `Uav`

| Key | Type |
|---|---|
| `IsUav` | `Boolean` |
| `IsSmallUav` | `Boolean` |
| `IsNewUav` | `Boolean` |
| `IsTargetDrone` | `Boolean` |

## `Components` (shared aircraft part system)

All drawn parts support base fields:

- `Pos` / `Position` (required)
- `Rot` / `Rotation`
- `PartName`

Shared component groups parsed for aircraft-family content:

- `Camera` (`YawSync`, `PitchSync`)
- `Canopy` (`MaxRotation`, `IsSliding`)
- `Hatch` (`MaxRotation`, `IsSliding`)
- `LightHatch` (`MaxRotation`, `IsSliding`)
- `WeaponBay` (`WeaponName`, `MaxRotation`, `IsSliding`)
- `RepelHook` (`Pos/Position`, `Interval`)
- `Rotation` (`Speed`, `AlwaysRotate`)
- `SteeringWheel` (`Direction`, `Pivot`)
- `Wheel` (`Position`, `Rotation`, `Direction`, `Pivot`, `PartName`)
- `LandingGear` (`MaxRotation`, `IsReverse`, `IsHatch`, `ArticulatedRotation`, `MaxArticulatedRotation`, `SlideVec`)
- `Weapon` (`WeaponNames`, `BarrelRot`, `RotBarrel`, `IsMissile`, `HideGM`, `Yaw`, `Pitch`, `RecoilBuf`, `Turret`, `Children`)
- `SearchLight` (`FixedDirection`, `Steering`, `Pos/Position`, `ColorStart`, `ColorEnd`, `Height`, `Width`, `Yaw`, `Pitch`, `StRot`)
- `TrackRoller`
- `Throttle` (`SlidePos`, `MaxAngle`)
- `CrawlerTrack` (`IsReverse`, `SegmentLength`, `ZOffset`, `TrackList` with at least 4 `[x,y]` points)

Type-specific component groups are documented on each vehicle page.

Implementation note: `RotBarrel` is accepted as a known key in parser validation, but only `BarrelRot` is currently used to set rotating-weapon behavior.
