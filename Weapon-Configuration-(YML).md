# Weapon configuration (YML)

This page documents all keys parsed by `WeaponParser` for `weapons/*.yml`.

## Root keys

| Key | Type | Notes |
|---|---|---|
| `DisplayName` | `String` | |
| `Type` | `String` | Lowercased internally. |
| `BaseDamage` | `Integer` | Base power. |
| `Ballistics` | `Map` | See section below. |
| `Camera` | `Map` | Weapon camera/mortar-radar settings. |
| `Missile` | `Map` | Lock/homing/radar/heat settings. |
| `Sound` | `Map` | Sound timing and sound events. |
| `Recoil` | `Map` | Recoil behavior. |
| `Submunition` / `Bomblet` | `Map` | Bomblet settings. |
| `Damage` | `Map` | Explosion damage multipliers by target category. |
| `Ammo` | `Map` | Ammo and reload settings. |
| `Render` | `Map` | Models, particles, muzzle, smoke, casings. |
| `Explosion` | `Map` | Explosion/fuse settings. |
| `Mode` | `Integer` | Clamped to `0..1000`. |
| `FixMode` | `Integer` | Clamped to `0..10`. |
| `Group` | `String` | Lowercased internally. |
| `FireCooldown` | `Integer` | |
| `CanLoadChunks` | `Boolean` | Chunk-loader mode. |
| `SwitchCooldown` | `Integer` | |
| `CrossType` | `Integer` | HUD reticle type field. |
| `RidableOnly` | `Boolean` | |
| `Accuracy` | `Number` | Clamped to `0..1000`. |
| `SelfDestruct` | `Boolean` | |
| `DispenseItem` | `Map` | Item dispenser payload settings. |
| `Length` | `Number` | Clamped to `1..300`. |
| `Radius` | `Number` | Clamped to `1..1000`. |
| `Target` | `String` | Target flags parser (see below). |
| `MarkTime` | `Integer` | Clamped `1..30000`, then +1 internally. |
| `DamageFactor` | `Map<String,Number>` | Damage factors by entity class. |
| `NTM` | `Map` | HBM:NTM compatibility block (see dedicated section). |

## `Ammo`

| Key | Type |
|---|---|
| `ReloadTime` | `Integer` (`3..1000`) |
| `MagSize` | `Integer` (`1..30000`) |
| `MaxAmmo` | `Integer` (`0..30000`) |
| `ResupplyCount` | `Integer` (`1..30000`) |
| `AmmoItems` | `List<Map>` |

`AmmoItems` entry keys:

- `Count` / `Num`
- `Loc` / `Name` (item id)
- `Meta` / `Damage`

## `Ballistics`

| Key | Type |
|---|---|
| `Acceleration` / `Accel` | `Number` (`0..100`) |
| `AccelerationInWater` | `Number` (`0..100`) |
| `Gravity` | `Number` (`-50..50`) |
| `GravityInWater` | `Number` (`-50..50`) |
| `VelocityInWater` | `Number` |
| `SpeedFactor` | `Number` |
| `SpeedFactorStartTick` | `Integer` |
| `SpeedFactorEndTick` | `Integer` |
| `SpeedDependsAircraft` | `Boolean` |
| `Piercing` | `Integer` (`0..1000`) |
| `FlakSpread` | `Number` |

## `Camera`

| Key | Type | Notes |
|---|---|---|
| `EnableMortarRadar` | `Boolean` | |
| `MortarRadarMaxDist` | `Number` | |
| `DisplayMortarDistance` | `Boolean` | |
| `FixPitch` | `Boolean` | |
| `RotationSpeedPitch` | `Number` (`0..100`) | |
| `Sight` | `String` | `movesight` -> rocket sight, `missilesight` -> lock sight. |
| `Zoom` | `Number` or `List<Number>` | List accepted. |

## `Missile`

| Key | Type |
|---|---|
| `MarkerRocket` | `Map` |
| `LaserGuidance` | `Boolean` |
| `HasLaserGuidancePod` | `Boolean` |
| `IsOffAxis` | `Boolean` |
| `GuidedTorpedo` | `Boolean` |
| `PredictTargetPos` | `Boolean` |
| `EnableBVR` | `Boolean` |
| `MinRangeBVR` | `Integer` |
| `ScanInterval` | `Integer` |
| `TickEndHoming` | `Integer` (`-1..100000`) |
| `PDHDNMaxDegree` | `Number` (`-1..90`) |
| `PDHDNMaxDegreeLockOutCount` | `Integer` (`0..200`) |
| `TurningFactor` | `Number` |
| `MaxDegreeOfMissile` | `Integer` (`0..100000`) |
| `Heat` | `Map` |
| `CanBeIntercepted` | `Boolean` |
| `LockOn` | `Map` |
| `Radar` | `Map` |

### `MarkerRocket`

| Key | Type |
|---|---|
| `Count` | `Integer` |
| `Spread` | `Integer` |
| `SpawnHeight` | `Integer` |
| `Acceleration` | `Integer` |

### `Heat`

| Key | Type |
|---|---|
| `isHeatMissile` | `Boolean` |
| `HeatCount` | `Integer` |
| `MaxHeatCount` | `Integer` |
| `AntiFlareCount` | `Integer` (`-1..200`) |

### `LockOn`

| Key | Type |
|---|---|
| `CanLockMissile` | `Boolean` |
| `Time` | `Integer` (`0..1000`) |
| `Delay` | `Integer` (`0..1000000`) |
| `MaxRange` | `Integer` (`0..2000`) |
| `MaxAngle` | `Integer` (`0..200`) |
| `MinHeight` | `Integer` (`-1..100`) |
| `PassiveRadarLockOutCount` | `Integer` (`0..200`) |
| `LockedChaffMax` | `Integer` |

### `Radar`

| Key | Type |
|---|---|
| `IsRadarMissile` | `Boolean` |
| `ActiveRadar` | `Boolean` |
| `PassiveRadar` | `Boolean` |

## `Sound`

| Key | Type |
|---|---|
| `Locations` | `Map` |
| `Delay` | `Integer` (`0..1000`) |
| `Volume` | `Number` (`0..1000`) |
| `Pitch` | `Number` (`0..1`) |
| `PitchRandom` | `Number` (`0..1`) |
| `HitSoundRange` | `Integer` |

`Locations` keys:

- `Hit`
- `Fire`
- `HitMetal`
- `Railgun`
- `WeaponSwitch`

Each supports string or structured sound registry mapping.

## `Recoil`

| Key | Type |
|---|---|
| `Power` | `Number` (`0..100`) |
| `Pitch` | `Number` |
| `Yaw` | `Number` |
| `PitchRange` | `Number` |
| `YawRange` | `Number` |
| `RecoverFactor` | `Number` |
| `BufferCount` | `Integer` |
| `BufferSpeed` | `Integer` |

Parser rule: if `BufferSpeed > BufferCount / 2`, it is reduced to `BufferCount / 2`.

## `Submunition` / `Bomblet`

| Key | Type |
|---|---|
| `Count` | `Integer` (`0..1000`) |
| `DeployTime` | `Integer` (`0..1000`) |
| `Spread` | `Number` (`0..1000`) |

## `Damage`

| Key |
|---|
| `ExplosionDamageVsLiving` |
| `ExplosionDamageVsPlayer` |
| `ExplosionDamageVsPlane` |
| `ExplosionDamageVsVehicle` |
| `ExplosionDamageVsTank` |
| `ExplosionDamageVsHeli` |

All values are numeric multipliers.

## `Explosion`

| Key | Type |
|---|---|
| `Power` | `Integer` |
| `Type` | `String` |
| `ProximityFuseDist` | `Number` (`0..2000`) |
| `DestructionPower` | `Integer` |
| `PowerUnderwater` | `Integer` |
| `ExplosionAltitude` | `Integer` |
| `FuseRebound` | `Number` (`0..100000`) |
| `FuseTime` | `Integer` |
| `FuseDelay` | `Integer` |
| `CanAirburst` | `Boolean` |
| `ExplosionAirburst` | `Integer` (`0..50`) |
| `Flaming` | `Boolean` |
| `FAE` / `FuelAir` | `Boolean` |
| `CanDestroyBlocks` | `Boolean` |

`CanDestroyBlocks` is inverted internally to `disableDestroyBlock`.

## `Render`

| Key | Type |
|---|---|
| `MuzzleFlashes` | `List<Map>` |
| `MuzzleSmoke` | `List<Map>` |
| `BulletModel` | `String` |
| `BombletModel` | `String` |
| `TrajectoryParticle` | `String` |
| `Smoke` | `Map` |
| `TrajectoryParticleStartTick` | `Integer` (`0..10000`) |
| `FlakParticlesCrack` | `Integer` (`0..300`) |
| `ParticlesFlak` | `Integer` (`0..100`) |
| `SpentCasings` | `Map` |

### `MuzzleFlashes` / `MuzzleSmoke` entries

Required fields in each entry:

- `Distance`
- `Size`
- `Range`
- `Age`
- `Count`
- `Color`

### `Render.Smoke`

| Key | Type |
|---|---|
| `DisableSmoke` | `Boolean` |
| `SmokeSize` | `Number` (`0..100`) |
| `SmokeNum` | `Integer` (`1..100`) |
| `SmokeMaxAge` | `Integer` (`2..1000`) |
| `BulletColorInWater` | `Hex color` |
| `BulletColor` | `Hex color` |

### `SpentCasings`

| Key | Type |
|---|---|
| `Name` | `String` |
| `Accel` / `Acceleration` | `Number` |
| `Yaw` | `Number` |
| `Pitch` | `Number` |
| `Scale` | `Number` |
| `Gravity` | `Number` |
| `Bound` | `Number` |

## `DispenseItem`

| Key | Type |
|---|---|
| `Location` / `Loc` / `Name` | `String` |
| `Meta` / `Damage` | `Integer` |
| `DispenseRange` | `Integer` (`1..100`) |

`Location/Loc/Name` should always be present.

## `Target` parsing

`Target` is parsed as a keyword string and converted to flags:

- `block` (special: only block target)
- `planes`
- `helicopters`
- `vehicles` or `tanks`
- `players`
- `monsters`
- `others`

Example:

```yaml
Target: "planes, helicopters, players"
```

## `DamageFactor`

Key can be either a built-in alias or a full class name:

- Built-in aliases: `Player`, `Heli`/`Helicopter`, `Plane`, `Ship`, `Tank`, `Vehicle`
- Custom: any loadable `Entity` class FQCN

Values are integer multipliers in parser input map.

---

## HBM / NTM compatibility (`NTM` block)

`NTM` enables HBM:NTM CE payload integration for this weapon.

Runtime behavior:

- `useHBM` is enabled when `NTM` exists.
- If mod id `hbm` is present, runtime handlers are loaded.
- If missing, CE logs a warning and weapon falls back to non-HBM behavior.

### `NTM` keys

| Key | Type |
|---|---|
| `PayloadType` / `Type` | `String` |
| `EffectOnly` | `Boolean` |
| `Mist` | `Map` |
| `MiniNuke` / `Muke` | `String` or `Map` |
| `VNT` | `Map` |
| `NT` | `Map` |

### Payload values

- `NTM_VNT` / `VNT`
- `NTM_NT` / `NT`
- `NTM_NUKE` / `NUKE`
- `NTM_MININUKE` / `MININUKE`
- `NTM_CHEMICAL` / `CHEMICAL`
- `NTM_MIST` / `MIST`

### `NTM.Mist`

| Key | Type |
|---|---|
| `FluidType` / `Fluid` | `String` |
| `CloudCount` / `Count` | `Integer` |
| `Width` | `Number` |
| `Height` | `Number` |
| `AreaSpread` / `Spread` | `Integer` |
| `Lifetime` | `Integer` |
| `LifetimeVariance` | `Integer` |

### `NTM.MiniNuke` / `NTM.Muke`

String presets:

- `SAFE`
- `TOTS`
- `LOW`
- `MEDIUM`
- `HIGH`

Map form keys:

| Key | Type |
|---|---|
| `UseTorex` | `Boolean` |
| `Safe` | `Boolean` |
| `BlastRadius` | `Number` |
| `KillRadius` | `Number` |
| `RadiationLevel` | `Number` |
| `Particle` | `String` |
| `ShrapnelCount` | `Integer` |
| `Resolution` / `Res` | `Integer` |
| `Attributes` / `Attrib` | `List<String>` |

### `NTM.VNT`

| Key | Type |
|---|---|
| `Attributes` | `Map<String,Object>` |
| `Effect` | `String` or `Map` |

`Effect` string values: `LARGE`, `STANDARD`, `MEDIUM`, `LOW`.

`Effect` map keys:

- `IsSmall`
- `CloudCount`
- `CloudScale`
- `CloudSpeedMult`
- `WaveScale`
- `DebrisCount`
- `DebrisSize`
- `DebrisRetry`
- `DebrisVelocity`
- `DebrisHorizontalDeviation`
- `DebrisVerticalOffset`
- `SoundRange`

### `NTM.NT`

| Key | Type |
|---|---|
| `Resolution` / `Res` | `Integer` |
| `Attributes` / `Attrib` | `List<String>` |
