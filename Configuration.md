# Configuration

McHeliCE currently has two independent configuration systems:

1. Runtime mod config: `config/mcheli.cfg`
2. Content pack config: YAML files in `mcheli_addons/<pack>/assets/mcheli/...`

Legacy TXT content configs are still loadable for compatibility, but all CE-specific features are YAML-only.

## Runtime mod config (`mcheli.cfg`)

### Reload behavior

- `/mcheli reconfig` reloads `mcheli.cfg`
- The server then syncs server-side settings to clients (camera limit, marker, lock range, rotation limit, etc.)

### File structure

`mcheli.cfg` is written in four blocks:

1. `[General]`
2. Damage multipliers (`DamageVs...` lines)
3. Ignore list (`IgnoreBulletHit = ...` repeated)
4. Command ACL (`CommandPermission = ...` repeated)
5. `[Key config]`

---

### `[General]` keys

| Key | Default | Notes |
|---|---|---|
| `TestMode` | `false` | Enables debug/test rendering helpers. |
| `__TextureAlphaDebug` | `1.0` | Debug alpha used by test rendering. |
| `EnableCommand` | `true` | Enables `/mcheli` command handling. |
| `PlaceableOnSpongeOnly` | `false` | Restricts aircraft placement logic to sponge-only mode. |
| `ItemDamage` | `true` | Wrench/tool item damage consumption. |
| `ItemFuel` | `true` | Fuel item consumption. |
| `AutoRepairHP` | `0.5` | Auto-repair threshold in aircraft logic. |
| `Explosion_DestroyBlock` | `true` | Allows explosions to destroy blocks. |
| `Explosion_FlamingBlock` | `true` | Allows fire placement from explosions. |
| `BulletBreakableBlocks` | `glass_pane, stained_glass_pane, tallgrass, double_plant, yellow_flower, red_flower, vine, wheat, reeds, waterlily` | Comma-separated block list breakable by bullets. |
| `Collision_DestroyBlock` | `true` | Enables block destruction from entity collision. |
| `Collision_Car_BreakableBlock` | `double_plant, glass_pane,stained_glass_pane` | Comma-separated block names. |
| `Collision_Car_BreakableMaterial` | `cactus, cake, gourd, leaves, vine, plants` | Comma-separated material names. |
| `Collision_Tank_BreakableBlock` | `nether_brick_fence` | Comma-separated block names. |
| `Collision_Tank_BreakableMaterial` | `cactus, cake, carpet, circuits, glass, gourd, leaves, vine, wood, plants` | Comma-separated material names. |
| `Collision_EntityDamage` | `true` | Tank/vehicle collision can damage entities. |
| `Collision_EntityTankDamage` | `false` | Tank-vs-tank style collision damage toggle. |
| `InfinityAmmo` | `false` | Infinite aircraft ammo status. |
| `InfinityFuel` | `false` | Infinite aircraft fuel status. |
| `DismountAll` | `false` | Client preference synchronized to server for dismount behavior. |
| `MountMinecartHeli` | `true` | Allows helicopter mount interaction with minecarts. |
| `MountMinecartPlane` | `true` | Allows plane/ship mount interaction with minecarts. |
| `MountMinecartVehicle` | `false` | Allows vehicle mount interaction with minecarts. |
| `MountMinecartTank` | `true` | Allows tank mount interaction with minecarts. |
| `PreventingBroken` | `false` | Prevent aircraft breaking behavior under configured conditions. |
| `DropItemInCreativeMode` | `false` | Creative dismount drop behavior toggle. |
| `BreakableOnlyPickaxe` | `false` | Restricts some break behavior to pickaxe usage. |
| `AllHeliSpeed` | `1.0` | Global helicopter speed multiplier. Clamped to `0..1000`. |
| `AllPlaneSpeed` | `1.0` | Global plane speed multiplier. Clamped to `0..1000`. |
| `AllShipSpeed` | `1.0` | Global ship speed multiplier. Clamped to `0..1000`. |
| `AllTankSpeed` | `1.0` | Global tank speed multiplier. Clamped to `0..1000`. |
| `HurtResistantTime` | `0.0` | Multiplier applied to vanilla hurt-resistant window. Clamped to `0..10000`. |
| `StingerLockRange` | `320.0` | Stinger lock range synced to clients. |
| `RangeFinderSpotDist` | `400` | Rangefinder spot distance. |
| `RangeFinderSpotTime` | `15` | Rangefinder spot time. |
| `RangeFinderConsume` | `true` | Whether spotting consumes rangefinder durability/charge path. |
| `EnablePutRackInFlying` | `true` | Allows rack operations while flying. |
| `EnableDebugBoundingBox` | `true` | Enables bounding box debug visualization toggle. |
| `DespawnCount` | `25` | Aircraft despawn timer factor. Minimum forced to `1`. |
| `HitBoxDelayTick` | `0` | Hitbox delay ticks. Clamped to `0..50`. |
| `EnableRotationLimit` | `false` | Enables global rotation limits synced to clients. |
| `PitchLimitMax` | `10` | Global max pitch limit. Clamped to `0..80`. |
| `PitchLimitMin` | `-10` | Global min pitch limit. Clamped to `-80..0`. |
| `RollLimit` | `35` | Global roll limit. Clamped to `0..80`. |
| `RangeOfGunner_VsMonster_Horizontal` | `80` | Gunner AI horizontal range vs monsters. |
| `RangeOfGunner_VsMonster_Vertical` | `160` | Gunner AI vertical range vs monsters. |
| `RangeOfGunner_VsPlayer_Horizontal` | `200` | Gunner AI horizontal range vs players. |
| `RangeOfGunner_VsPlayer_Vertical` | `300` | Gunner AI vertical range vs players. |
| `FixVehicleAtPlacedPoint` | `true` | Vehicle placement stabilization behavior. |
| `KillPassengersWhenDestroyed` | `false` | If true, destroyed aircraft kills passengers. |
| `InvertMouse` | `false` | Inverts camera/flight mouse input. |
| `MouseSensitivity` | `10.0` | CE mouse sensitivity scalar. |
| `MouseControlStickModeHeli` | `false` | Helicopter stick mode on mouse input. |
| `MouseControlStickModePlane` | `false` | Plane stick mode on mouse input. |
| `MouseControlFlightSimMode` | `false` | Flight-sim style plane control mode. |
| `AutoThrottleDownHeli` | `true` | Client preference synced for heli auto-throttle down. |
| `AutoThrottleDownPlane` | `false` | Client preference synced for plane auto-throttle down. |
| `AutoThrottleDownTank` | `false` | Client preference synced for tank auto-throttle down. |
| `SwitchWeaponWithMouseWheel` | `true` | Enables wheel-based weapon switching. |
| `LWeaponAutoFire` | `false` | Auto-fire behavior for light weapons. |
| `DisableItemRender` | `1` | Item render suppression mode (`0..3`, `1` recommended by code comment). |
| `HideKeybind` | `false` | Hides on-screen keybind hints in GUIs. |
| `RenderDistanceWeight` | `10.0` | Aircraft render distance weight. |
| `MobRenderDistanceWeight` | `1.0` | Entity render distance weight. Clamped to `0.1..10`. |
| `CreativeTabIconItem` | `fuel` | Main tab icon item id/path. |
| `CreativeTabIconHeli` | `ah-64` | Helicopter tab icon. |
| `CreativeTabIconPlane` | `f22a` | Plane tab icon. |
| `CreativeTabIconShip` | `project1204` | Ship tab icon. |
| `CreativeTabIconTank` | `merkava_mk4` | Tank tab icon. |
| `CreativeTabIconVehicle` | `mk15` | Vehicle tab icon. |
| `DisableShader` | `false` | Disables shader path use even if supported. |
| `DefaultExplosionParticle` | `false` | Uses default explosion particle behavior instead of CE variant path. |
| `AliveTimeOfCartridge` | `200` | Cartridge entity lifetime. |
| `HitMarkColor` | `255, 255, 0, 0` | Format: `Alpha, Red, Green, Blue` (0..255 each). |
| `SmoothShading` | `true` | Global smooth shading toggle for model renders. |
| `EnableModEntityRender` | `true` | Enables CE custom mod-entity render path. |
| `DisableRenderLivingSpecials` | `true` | Disables living-special overlays in CE hook. |
| `DisplayHUDThirdPerson` | `false` | Show vehicle HUD in third person view. |
| `DisableThirdPersonCameraDistChange` | `false` | Disables camera distance scrolling when true. |
| `EnableReplaceTextureManager` | `true` | Enables CE texture manager replacement path. |
| `DisplayEntityMarker` | `true` | Enables entity markers. |
| `EntityMarkerSize` | `10.0` | Marker size, forced `>= 0`. |
| `BlockMarkerSize` | `10.0` | Block marker size, forced `>= 0`. |
| `ReplaceRenderViewEntity` | `true` | Enables render-view-entity replacement path. |

---

### Damage multiplier lines (`DamageVs...`)

These are not inside `[General]`; they are plain repeated lines written after `[General]`.

Supported keys:

- `DamageVsEntity`
- `DamageVsLiving`
- `DamageVsPlayer`
- `DamageVsMCHeliAircraft`
- `DamageVsMCHeliTank`
- `DamageVsMCHeliVehicle`
- `DamageVsMCHeliOther`
- `DamageMCHeliAircraftByExternal`
- `DamageMCHeliTankByExternal`
- `DamageMCHeliVehicleByExternal`
- `DamageMCHeliOtherByExternal`

Value format:

- `factor`
- `factor, classSubstring`

Examples:

```ini
DamageVsEntity = 1.0
DamageVsPlayer = 0.8
DamageMCHeliAircraftByExternal = 0.5, flansmod
```

If missing, default `1.0` entries are auto-inserted in correction pass.

---

### Ignore bullet hit list

Repeatable line:

```ini
IgnoreBulletHit = fully.qualified.ClassName
```

If no entries exist, CE injects defaults for old Flan projectile classes.

---

### Command ACL lines

Repeatable line:

```ini
CommandPermission = commandName:player1, player2, player3
```

This controls non-op access to `/mcheli <subcommand>` entries.

---

### `[Key config]` keys

| Key | Default |
|---|---|
| `KeyUp` | `W` |
| `KeyDown` | `S` |
| `KeyRight` | `D` |
| `KeyLeft` | `A` |
| `KeySwitchGunner` | `H` |
| `KeySwitchHovering` | `SPACE` |
| `KeySwitchWeapon1` | `-98` (mouse middle) |
| `KeySwitchWeapon2` | `G` |
| `KeySwitchWeaponMode` | `X` |
| `KeyReloadWeapon` | `R` |
| `KeyZoom` | `Z` |
| `KeyCameraMode` | `C` |
| `KeyUnmountMob` | `Y` |
| `KeyFlare` | `V` |
| `KeyExtra` | `F` |
| `KeyCameraDistanceUp` | `PRIOR` (PageUp) |
| `KeyCameraDistanceDown` | `NEXT` (PageDown) |
| `KeyFreeLook` | `LCONTROL` |
| `KeyGUI` | `I` |
| `KeyGearUpDown` | `B` |
| `KeyPutToRack` | `J` |
| `KeyDownFromRack` | `U` |
| `KeyScoreboard` | `L` |
| `KeyMultiplayManager` | `M` |

---

### Runtime flags in file

If present as a standalone line (no `=`), this also affects runtime behavior:

- `McHeliOutputDebugLog`

---

### Defined in code but not persisted by current writer

These fields exist in code but are not currently part of the written/read `[General]`/`[Key config]` arrays:

- `DisplayMarkThroughWall`
- `Collision_Car_NoBreakBlock`
- `Collision_Tank_NoBreakBlock`
- `WaitForModels`
- `KeyAttack`
- `KeyUseWeapon`
- Legacy item/block id entries (`ItemID_*`, `BlockID_*`)

---

## YAML content configuration

All YAML keys are documented on the type pages below.

- [Aircraft configuration (YML)](Aircraft-configuration-(YML))
- [Helicopter configuration (YML)](Helicopter-Configuration-(YML))
- [Plane configuration (YML)](Plane-Configuration-(YML))
- [Tank configuration (YML)](Tank-Configuration-(YML))
- [Ship configuration (YML)](Ship-Configuration-(YML))
- [Vehicle configuration (YML)](Vehicle-Configuration-(YML))
- [Weapon configuration (YML)](Weapon-Configuration-(YML))
- [HUD configuration (YML)](HUD-Configuration-(YML))
- [Throwable configuration (YML)](Throwable-Configuration-(YML))

HBM/NTM payload configuration is documented in [Weapon configuration (YML)](Weapon-Configuration-(YML)).
