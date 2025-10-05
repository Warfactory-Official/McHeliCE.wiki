# MCHeli Aircraft Configuration Reference (English Translation)

## General Aircraft Configuration (Common Settings)

> Applies to helicopters, planes, ground weapons, and vehicles.  
> File example: `helicopters/abc.txt`, `planes/abc.txt`, `vehicles/abc.txt`, etc.

---

### ⚠ Important
- The configuration file and model can be reloaded **without restarting Minecraft**.  
  → Enter the aircraft → press **R** (open refuel menu) → **MOD Option → Development → Reload aircraft setting**  
- For textures and sounds, use Minecraft’s built-in reload:  
  → Press **Esc → Options → Resource Packs → Done**

---

### Basic Info
```
DisplayName = AH-6 Killer Egg
AddDisplayName = ja_JP, AH-6 キラーエッグ
ItemID = 28801
```
- `DisplayName`: Name displayed in-game (ASCII only).  
- `AddDisplayName`: Adds localized names, e.g. Japanese (UTF-8 encoding required).  
- `ItemID`: (Legacy) Item ID, used only for versions before 1.7.2.

---

### Behavior and Restrictions
```
Invulnerable = true
CreativeOnly = true
```
- `Invulnerable`: Makes the aircraft indestructible (useful for base defense).  
- `CreativeOnly`: Only creative players can place or pick up the vehicle.

---

### Textures
```
AddTexture = sh60-us-1
AddTexture = sh60-jp-1
```
- Add extra texture options (omit `.png`).  
- Default texture uses the same name as the config file.

---

### Camera Settings
```
ThirdPersonDist = 12
CameraPosition = 0.0, 1.1, 3.7
CameraZoom = 3
```
- `ThirdPersonDist`: Default 3rd-person distance (PageUp/PageDown adjusts by 4 blocks).  
- `CameraPosition`: X, Y, Z of camera; multiple lines allow cycling views with **H**.  
- `CameraZoom`: Max zoom factor.

---

### HUD Configuration
```
HUD = heli, heli_gnr, none, gunner
```
- Sets the HUD per seat (pilot, gunner, etc.).  
- If omitted, defaults are used depending on vehicle type:  
  - Helicopter: `heli, heli_gnr, gunner...`  
  - Plane: `plane, plane, gunner...`  
  - Vehicle: `vehicle`  
- Even 1-seat aircraft with gunner mode should define at least two entries (`heli, heli_gnr`).

---

### Feature Toggles
```
EnableGunnerMode = true
EnableNightVision = true
EnableEntityRadar = false
```
- `EnableGunnerMode`: Allows toggling gunner mode.  
- `EnableNightVision`: Enables night vision toggle.  
- `EnableEntityRadar`: Enables radar display.

---

### Motion and Physics
```
Speed = 0.6
MotionFactor = 0.96
Gravity = -0.04
GravityInWater = -0.04
StepHeight = 2.5
```
- `Speed`: Base movement speed multiplier.  
- `MotionFactor`: Drag/friction factor (0.0–1.0; smaller = more slowdown).  
- `Gravity`: Downward pull (negative value falls down).  
- `GravityInWater`: Gravity underwater.  
- `StepHeight`: How high it can climb over blocks.

---

### Rotation / Movement Limits
```
MobilityYaw
MobilityYawOnGround
MobilityRoll
MobilityPitch
MinRotationPitch / MaxRotationPitch
MinRotationRoll / MaxRotationRoll
```
- `MobilityYaw`: Turning speed (horizontal).  
- `MobilityYawOnGround`: Same but only when grounded.  
- `MobilityRoll`: Roll speed.  
- `MobilityPitch`: Pitch speed or gun elevation for ground weapons.  
- `Min/MaxRotationPitch`: Pitch angle limits (e.g. -80–80°).  
- `Min/MaxRotationRoll`: Roll angle limits (same ranges).  
  > Enabling limits affects both axes for aircraft.

---

### Seats
```
AddSeat = -0.45, 0.80, 1.20
AddGunnerSeat = -0.45, 0.80, 1.20, 0.0, 2.00, -1.01, true, -60, 78, true
AddFixRotSeat = -0.45, 0.80, 1.20, 0.0, 2.00, -1.01, true, -50, 40
```
- Defines passenger or gunner seats.  
- 1st seat = pilot.  
- `AddGunnerSeat`: Adds seat with camera viewpoint (can switch with **H**).  
- `AddFixRotSeat`: Same, but fixed-angle camera (Ctrl = Free Look).  
- Fourth param (true/false): Whether seat follows pilot’s facing (for turrets).

---

### Loading / Mounting (Carrier System)
```
AddRack = helicopter/vehicle / t-4, 0.0, 1.4, -4.7, 0.0, 1.0, -16.1, 5.0, 100000
RideRack = c5, 1
```
- `AddRack`: Defines mounts for carrying other entities (containers, aircraft, etc.).  
  - Params: entity type, position, entry point, radius, parachute altitude, yaw/pitch offset.  
- `RideRack`: Used on the *carried* entity to define where it mounts.  
- Supports composite types like `container / helicopter / t-4`.

---

### Seat Exclusions
```
ExclusionSeat = 15, 17
```
- Prevents certain seats/racks from being occupied simultaneously.  
- Seat numbers are assigned in the order seats → racks.

---

### Weapons
```
AddWeapon = m230, 0.00, 0.90, 2.54, 0.0, 0.0, true, 2
AddTurretWeapon = hydra70, 0.00, 0.90, 2.54, 0.0, 0.0, true, 1, 0,-60,60, 0,25
```
- Adds weapons (matches files in `weapons/`).  
- Params: weapon name, pos (X,Y,Z), rotation, pilot usability, seat, yaw/pitch limits.  
- `AddTurretWeapon`: Like `AddWeapon`, but tied to turret rotation.  
- If same weapon is listed twice (e.g. `m134`), both act as one weapon.

---

### Searchlights
```
AddSearchLight = ...
AddFixedSearchLight = ...
AddSteeringSearchLight = ...
AddPartLightHatch = ...
```
- `AddSearchLight`: Follows player direction.  
- `AddFixedSearchLight`: Fixed beam.  
- `AddSteeringSearchLight`: Rotates with steering angle.  
- `AddPartLightHatch`: Model part that opens while light is on.

---

### Crafting
```
AddRecipe = " Y ", "YXY", " YD", X, iron_block, Y, iron_ingot, D, dye,2
AddShapelessRecipe = iron_block, iron_ingot, dye,2
```
- Adds shaped or shapeless crafting recipes (same format as Forge `GameRegistry.addRecipe`).  
- Uses standard item IDs from Minecraft Wiki (e.g. `minecraft:iron_block`).

---

### Miscellaneous Parameters
```
FlareType = 1
Float = true
FloatOffset = -1.0
SubmergedDamageHeight = 2
MaxHP = 100
ArmorDamageFactor = 0.5
ArmorMinDamage = 5
ArmorMaxDamage = 500
InventorySize = 18
DamageFactor = 0.2
Sound = heli
```
- `FlareType`: 0 = none, 1 = normal, 2 = large aircraft, 3/4/5 = side/front/down, 10 = smoke launcher.  
- `Float`: Can float on water; `FloatOffset` adjusts floating height.  
- `SubmergedDamageHeight`: Max submerged height before taking water damage.  
- `MaxHP`: Durability.  
- `ArmorDamageFactor`: Damage reduction factor (0.5 = half).  
- `ArmorMinDamage`: Minimum effective damage threshold.  
- `ArmorMaxDamage`: Damage cap per hit.  
- `InventorySize`: Vehicle storage size (multiple of 9).  
- `DamageFactor`: Scales damage to the player.  
- `Sound`: Engine sound file (e.g. `sounds/heli.ogg`).

---

### UAV / Target Drone
```
UAV = true
SmallUAV = true
TargetDrone = true
```
- `UAV`: Makes it unmanned; only UAV stations can spawn/control it.  
- `SmallUAV`: Handheld UAV controller can operate it.  
- `TargetDrone`: Acts as an autonomous drone that flies and circles continuously.

---

### Extra Visual & Interaction Options
```
SmoothShading = false
HideEntity = false
EntityWidth = 0.9
EntityHeight = 0.9
EntityPitch = 45
EntityRoll = 20
CanRide = false
```
- `SmoothShading`: Enables/disables model smoothing.  
- `HideEntity`: Hides rider models.  
- `EntityWidth/Height`: Rider render scaling.  
- `EntityPitch/Roll`: Rider rotation offsets.  
- `CanRide`: Disables boarding if false.

---

### Misc. Systems
```
FuelSupplyRange = 25
AmmoSupplyRange = 35
MaxFuel = 600
FuelConsumption = 0.5
Stealth = 0.5
EnableParachuting = true
MobDropOption = 0.0, 0.0, -11.5, 10
```
- `FuelSupplyRange` / `AmmoSupplyRange`: Auto-refuel/reload nearby vehicles.  
- `MaxFuel` / `FuelConsumption`: Fuel capacity and usage per second.  
- `Stealth`: Reduces missile lock-on efficiency.  
- `EnableParachuting`: Allows passengers to parachute (spacebar to drop).  
- `MobDropOption`: Drop position and timing.
