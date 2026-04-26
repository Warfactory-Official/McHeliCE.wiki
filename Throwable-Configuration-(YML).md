# Throwable configuration (YML)

This page documents keys parsed by `ThrowableParser` for throwable YAML files.

## Root keys

| Key | Type | Notes |
|---|---|---|
| `DisplayName` | `String` or `Map<String,String>` | Map supports `DEFAULT` + language keys. |
| `Author` | `String` | Metadata only. |
| `ItemID` | `Integer` | Legacy compatibility field. |
| `Recepie` | `Map` | Typo is intentional (`Recepie`). |
| `Sound` | `Map` | `Volume/Vol`, `Pitch`. |
| `Power` | `Integer` | Clamped to `0..Integer.MAX_VALUE`. |
| `Acceleration` | `Number` | Clamped to `0..100`. |
| `AccelerationInWater` | `Number` | Clamped to `0..100`. |
| `DispenseAcceleration` | `Number` | Clamped to `0..1000`. |
| `Explosion` | `Integer` | Clamped to `0..50`. |
| `DelayFuse` | `Integer` | Clamped to `0..100000`. |
| `Bound` | `Number` | Clamped to `0..100000`. |
| `TimeFuse` | `Integer` | Clamped to `0..100000`. |
| `Flaming` | `Boolean` | |
| `StackSize` | `Integer` | Clamped to `1..64`. |
| `ProximityFuseDist` | `Number` | Clamped to `0..20`. |
| `Accuracy` | `Number` | Clamped to `0..1000`. |
| `AliveTime` | `Integer` | Clamped to `0..1000000`. |
| `Bomblet` | `Integer` | Clamped to `0..1000`. |
| `BombletSpread` | `Number` | Clamped to `0..1000`. |
| `Gravity` | `Number` | Clamped to `-50..50`. |
| `GravityInWater` | `Number` | Clamped to `-50..50`. |
| `Particle` | `String` | Lowercased internally. |
| `Smoke` | `Map` | See below. |

## `Recepie`

| Key | Type |
|---|---|
| `isShaped` | `Boolean` |
| `Pattern` | `List<String>` |

## `Sound`

| Key | Type |
|---|---|
| `Volume` / `Vol` | `Number` (`0..10`) |
| `Pitch` | `Number` (`1..10`) |

## `Smoke`

| Key | Type |
|---|---|
| `DisableSmoke` | `Boolean` |
| `Size` | `Number` (`0..1000`) |
| `Count` | `Integer` (`0..1000`) |
| `Color` | `Hex color` |
| `Velocity` | `Map` |

Intended `Velocity` schema:

- `Vertical` / `Y`
- `Horizontal` / `X`

Current parser caveat: due an implementation bug, nested `Velocity` subkeys are not applied correctly in the current build.
