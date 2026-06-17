# Weapon configuration (YML)

This page documents all keys parsed by `WeaponParser` for `weapons/*.yml`.

## Root keys

| Key | Type | Notes |
|---|---|---|
| `DisplayName` | `String` | |
| `Type` | `String` | Weapon behavior class — see [Weapon types](#weapon-types). Lowercased internally. |
| `BaseDamage` | `Integer` | Base power. |
| `Ballistics` | `Map` | See section below. |
| `Camera` | `Map` | Weapon camera/mortar-radar settings. |
| `Missile` | `Map` | Lock/homing/radar/heat settings. |
| `Sound` | `Map` | Sound timing and sound events. |
| `Recoil` | `Map` | Recoil behavior. |
| `Submunition` / `Bomblet` | `Map` | Bomblet / air-spread / AHEAD settings. |
| `Buckshot` | `Map` | Multi-pellet (shotgun) settings. |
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

## Weapon types

The `Type` value selects the weapon's firing behavior. Registered values:

| `Type` | Behavior |
|---|---|
| `machinegun1` | Standard automatic gun (rapid, single bullet per shot). |
| `machinegun2` | Alternate automatic gun variant. |
| `buckshot` | **Shotgun** — fires a cone of pellets in one shot. See the [`Buckshot`](#buckshot) block. |
| `rocket` | Unguided rocket. |
| `mkrocket` | Marker rocket (spawns marker sub-rockets; see `Missile.MarkerRocket`). |
| `bomb` | Gravity bomb. |
| `cas` | Close-air-support strafing gun. |
| `tvmissile` | TV/camera-guided missile. |
| `torpedo` | Underwater torpedo. |
| `asmissile` | Air-to-surface missile. |
| `aamissile` | Air-to-air missile. |
| `atmissile` | Anti-tank missile. |
| `smoke` | Smoke launcher. |
| `dispenser` | Item dispenser (see `DispenseItem`). |
| `targetingpod` | Laser/target designator pod (no projectile). |
| `railgun` | **Charge-up kinetic slug** — a high-power round that spins up before firing. Charge time is `Missile.LockOn.Time`; the spin-up sound is `Sound.Locations.Railgun`. |
| `laser` | **Hit-scan directed-energy beam** — instant ray to the first block/entity hit, server-authoritative, rendered as a beam (VBO). Reads `Length` (range), `Radius` (beam width), `Render.Smoke.BulletColor` (beam color), `Explosion.FuseTime` (beam lifetime in ticks), the `Damage` block, `BaseDamage` and `Recoil`. Applies fire + ranged `PotionEffect`s to anything it hits. |
| `dummy` | No-op placeholder (used for empty/cosmetic slots). |

> **Bold** types — `buckshot`, `railgun` and `laser` — are McHeli CE additions.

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
| `ProximityFuseTick` | `Integer` | Earliest tick the proximity fuse can trigger (arming delay). `< 0` = always armed. |
| `ProximityFuseDamage` | `Number` | Direct (non-blast) damage applied to the intercepted target on a proximity burst. |
| `ProximityFuseHeight` | `Integer` | Detonation height/standoff for the proximity burst. |

> **Proximity fuse + AHEAD.** `ProximityFuse*` lets a round detonate near an aircraft (or a locked, interceptable projectile) instead of on contact — see also `Explosion.ProximityFuseDist`. Combined with the [`Submunition`](#submunition--bomblet) `Ahead` option this drives AHEAD-style airburst cluster munitions. See [Airburst & AHEAD](#airburst--ahead).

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

Controls cluster sub-munitions, mid-air bullet spreading and AHEAD airburst payloads. Sub-munition projectiles use the model from [`Render.BombletModel`](#render).

| Key | Type | Notes |
|---|---|---|
| `Count` | `Integer` (`0..1000`) | Number of bomblets deployed. |
| `DeployTime` | `Integer` (`0..1000`) | Ticks before the bomblets are released. |
| `Spread` | `Number` (`0..1000`) | Bomblet scatter spread. |
| `SpawnInAir` | `Boolean` | Continuously spawn child projectiles in flight (vs. only on deploy). |
| `SpawnMaxNum` | `Integer` | Total cap on spawned child projectiles. |
| `SpawnIntervalTick` | `Integer` | Ticks between spawn bursts. |
| `SpawnPerNum` | `Integer` | Child projectiles released per burst. |
| `SpawnInheritSpeed` | `Boolean` | Children inherit the parent's velocity. |
| `DestructAfterSpawn` | `Boolean` | Parent self-destructs once it has finished spawning. |
| `Ahead` | `Boolean` | Enable **AHEAD** mode — the round bursts into a forward cone of sub-projectiles at the fuse solution (anti-air programmable airburst). |
| `AheadSolveIntervalTick` | `Integer` | How often the AHEAD time-to-burst solution is recomputed. |

## `Buckshot`

Shotgun-style multi-pellet fire (`Type: buckshot`).

| Key | Type | Notes |
|---|---|---|
| `Count` | `Integer` (`1..1000`) | Number of pellets per shot. |
| `PayloadType` / `Payload` | `String` | Pellet payload: `BULLET` (default) or `ROCKET`. |

## Airburst & AHEAD

Three layers combine to make a round burst in the air instead of on impact:

1. **Simple distance airburst** — `Explosion.CanAirburst` + `Explosion.ExplosionAirburst` make a round explode after travelling a set distance.
2. **Proximity fuse** — `Missile.LockOn.ProximityFuseTick` / `ProximityFuseDamage` / `ProximityFuseHeight` (plus `Explosion.ProximityFuseDist`) make the round detonate when it predicts a near-miss against an aircraft or a locked, interceptable projectile.
3. **AHEAD cluster** — `Submunition.Ahead: true` makes the round release a forward cone of sub-projectiles (model from `Render.BombletModel`) at the computed burst point, governed by the `Spawn*` keys above and `AheadSolveIntervalTick`. Ideal for programmable anti-air flak.

Example (AHEAD flak round):

```yaml
Type: rocket
Explosion:
  Power: 2
  CanAirburst: true
Missile:
  LockOn:
    ProximityFuseTick: 10
    ProximityFuseDamage: 6.0
    ProximityFuseHeight: 4
Submunition:
  Ahead: true
  AheadSolveIntervalTick: 5
  Count: 24
  Spread: 12.0
  SpawnInheritSpeed: true
  DestructAfterSpawn: true
Render:
  BombletModel: my_flak_pellet
```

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
| `ThroughWall` | `Boolean` |
| `ThroughWallFactor` | `Number` |
| `NewBreak` | `Boolean` |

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

| Key | Type | Description |
|---|---|---|
| `PayloadType` / `Type` | `String` | Which HBM payload to detonate on impact. See [Payload values](#payload-values). Required — without it the block does nothing. |
| `EffectOnly` | `Boolean` | **Cosmetic-only switch (default `false`).** When `true`, only the payload's *visual* effect is shown and **no actual explosion or damage is produced** — this also suppresses MCHeli's own `Explosion` block. For a nuke that actually detonates and destroys terrain, leave this `false` (or omit it). See [EffectOnly](#effectonly--important). |
| `Mist` | `Map` | Sub-block; **required** when `PayloadType` is `MIST`. See [`NTM.Mist`](#ntmmist). |
| `MiniNuke` / `Muke` | `String` or `Map` | Sub-block; **required** when `PayloadType` is `MININUKE`. See [`NTM.MiniNuke` / `NTM.Muke`](#ntmmininuke--ntmmuke). |
| `VNT` | `Map` | Sub-block; **required** when `PayloadType` is `VNT`. See [`NTM.VNT`](#ntmvnt). |
| `NT` | `Map` | Sub-block; **required** when `PayloadType` is `NT`. See [`NTM.NT`](#ntmnt). |
| `Fire` / `Phosphorus` / `Splash` | `Map` | Sub-block; **required** when `PayloadType` is `FIRE` / `PHOSPHORUS` / `BALEFIRE`. See [`NTM.Fire`](#ntmfire). |

> The mere presence of an `NTM` block enables `useHBM`. If HBM:NTM CE is **not** installed, the weapon logs a warning and behaves as an ordinary (non-HBM) weapon.

### Payload values

`PayloadType` accepts either spelling (case-insensitive):

| Value | Needs sub-block? | What it does |
|---|---|---|
| `NUKE` / `NTM_NUKE` | No | Full-scale HBM nuke. Blast radius = [`Explosion.DestructionPower`](#explosion) (falls back to `Explosion.Power` if unset). |
| `MININUKE` / `NTM_MININUKE` | **Yes** — `MiniNuke` / `Muke` | Tactical "muke". All tuning comes from the sub-block. |
| `NT` / `NTM_NT` | **Yes** — `NT` | Generic HBM nuke-type explosion. **Has no cosmetic-only visual** — with `EffectOnly: true` it produces nothing. |
| `VNT` / `NTM_VNT` | **Yes** — `VNT` | Volumetric nuke effect. |
| `CHEMICAL` / `NTM_CHEMICAL` | Uses the `Chemical` settings | Chlorine cloud. **Ignores `EffectOnly`** (always spawns the cloud). |
| `MIST` / `NTM_MIST` | **Yes** — `Mist` | Fluid mist cloud. **Has no cosmetic-only visual** — with `EffectOnly: true` it produces nothing. |
| `FIRE` / `PHOSPHORUS` / `BALEFIRE` / `NTM_FIRE` | **Yes** — `Fire` | Lingering fire / phosphorus "splash" (HBM `EntityFireLingering`) plus matching flame particles. With `EffectOnly: true`, only the particle burst is drawn (no damaging lingering fire). |

### EffectOnly — important

`EffectOnly: true` is **purely cosmetic** — it is *not* needed to "enable" a payload. It tells the payload to skip its real explosion and (for payloads that have one) draw only the visual. It **also disables MCHeli's normal `Explosion`**, so the projectile deals no explosion damage and breaks no blocks at all.

A common mistake (and the reason a "nuke" can look like it does nothing): setting `EffectOnly: true` while expecting destruction. For a damaging nuke, use:

```yaml
Type: bomb
Explosion:
  Power: 20
  DestructionPower: 20      # <- nuke blast radius for NUKE
NTM:
  PayloadType: NUKE
  EffectOnly: false         # or omit; default is false
```

Use `EffectOnly: true` only when you deliberately want a harmless mushroom-cloud "prop" (and note `NT`/`MIST` render nothing in that mode, `FIRE` draws only its flame particles, and `CHEMICAL` ignores the flag entirely).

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

The "vanilla-NT" explosion is fully composable: it is assembled from a **block allocator**, **block
processor**, **entity processor**, **player processor**, and any number of **SFX**, each of which can
be tuned and decorated with modifiers (fire/balefire/debris block effects, custom damage handlers,
drop-chance/fortune mutators, etc.).

| Key | Type | Description |
|---|---|---|
| `Preset` | `String` | One-shot starting point applied *before* the keys below: `STANDARD` (default vanilla-style blast) or `AMAT` (antimatter — no drops, ×2 range, radiation damage). Anything in `Attributes` / `SFX` then overrides individual pieces. Optional. |
| `Attributes` | `Map<String,Object>` | The processor + SFX config (see below). Optional when `Preset` is set. |
| `Effect` | `String` or `Map` | MCHeli's own particle burst (cloud/debris), drawn in addition to any HBM SFX. |

#### `Attributes` — processors & SFX

Each of these optional sub-keys builds one HBM object. `SFX` is a **list** of such objects; the rest
are single objects:

- `BlockAllocator`, `BlockProcessor`, `EntityProcessor`, `PlayerProcessor`
- `SFX` — list of `IExplosionSFX` (e.g. `ExplosionEffectStandard`, `ExplosionEffectWeapon`)

Each object map uses:

| Field | Meaning |
|---|---|
| `Type` | Simple class name from HBM's `com.hbm.explosion.vanillant.standard` package (e.g. `BlockProcessorStandard`, `BlockAllocatorStandard`, `EntityProcessorStandard`, `PlayerProcessorStandard`, `BlockMutatorFire`, `BlockMutatorBalefire`, `BlockMutatorDebris`, `CustomDamageHandlerAmat`, `DropChanceMutatorStandard`, `ExplosionEffectStandard`, `ExplosionEffectWeapon`). |
| `Constructor` | Optional list of constructor arguments (matched by arity + type), e.g. `[50.0]` for `CustomDamageHandlerAmat(float)`. |
| *other keys* | Each remaining key calls the like-named builder method (PascalCase → camelCase). A **nested map** builds a sub-object and is passed to that setter (so interface-typed setters like `WithBlockEffect`/`WithDamageMod`/`WithChance`/`WithFortune` work). A **boolean `true`** invokes the matching **no-arg** builder (e.g. `NoDrop: true` → `setNoDrop()`, `AllowSelfDamage: true` → `allowSelfDamage()`). A scalar is passed as a single argument (e.g. `Fortune: 3` → `setFortune(3)`, `WithRangeMod: 2.0`). |

Example — an incendiary VNT that sets fire to destroyed blocks and applies an antimatter damage handler:

```yaml
NTM:
  PayloadType: VNT
  VNT:
    Preset: STANDARD
    Attributes:
      BlockProcessor:
        Type: BlockProcessorStandard
        WithBlockEffect: { Type: BlockMutatorFire }   # fire on destroyed blocks
        NoDrop: true                                  # no-arg builder toggle
      EntityProcessor:
        Type: EntityProcessorStandard
        WithRangeMod: 1.5
        WithDamageMod: { Type: CustomDamageHandlerAmat, Constructor: [50.0] }
      SFX:
        - { Type: ExplosionEffectStandard }
```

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

### `NTM.Fire`

Lingering fire / phosphorus "splash" — spawns one or more HBM `EntityFireLingering` zones, optionally with a matching flame particle burst.

| Key | Type | Default | Description |
|---|---|---|---|
| `FireType` / `Type` | `String` | `DIESEL` | Fire variant: `DIESEL` (or `FIRE`), `BALEFIRE`, `PHOSPHORUS` (`WP`), `OXY`, `BLACK`. |
| `Count` | `Integer` | `1` | Number of fire zones to spawn. |
| `Width` | `Number` | `5` | Fire area width. |
| `Height` | `Number` | `3` | Fire area height. |
| `AreaSpread` / `Spread` | `Integer` | `0` | Random horizontal scatter radius applied per spawn (`0` = exact impact point). |
| `Lifetime` | `Integer` | `150` | Burn duration in ticks. |
| `LifetimeVariance` | `Integer` | `0` | Random extra ticks added to each spawn's lifetime. |
| `Particles` | `Boolean` | `true` | Also spawn the matching flame particle burst (balefire keeps its distinct visual; other types use the standard fire effect). |

Example — a white-phosphorus splash:

```yaml
Type: bomb
NTM:
  PayloadType: PHOSPHORUS
  Fire:
    Type: PHOSPHORUS
    Count: 4
    Width: 6
    Height: 3
    Spread: 3
    Lifetime: 160
    Particles: true
```
