# MCHeli Tank Configuration Reference (English Translation)

## Tank Configuration

> Applies to files like:  
> `tanks/abc.txt`, `models/tanks/abc.obj`, `textures/tanks/abc.png`, `textures/items/abc.png`  
> (All file names must be lowercase.)

---

### Required Files
To add a new tank, you must prepare **four files** (all lowercase):
- `tanks/` → tank configuration file (`abc.txt`)
- `models/tanks/` → model file (`abc.obj`)
- `textures/tanks/` → texture file (`abc.png`)
- `textures/items/` → inventory icon (`abc.png`)

---

### DefaultFreelook
```
DefaultFreelook = true
```
- Enables free-look mode immediately after entering the tank.
- Mainly used for tanks to allow easier turret control.

---

### Ground Tilt Adjustment
```
OnGroundPitchFactor = 2.0
OnGroundRollFactor  = 1.3
```
- Controls how fast the tank tilts to match terrain slope.  
- Higher = tilts more quickly.  
  - Fast vehicles → larger values  
  - Slow vehicles → smaller values  
- If too high → screen shakes violently.  
- If too low → tank may clip into the ground instead of adjusting.

---

### Camera Rotation Speed
```
CameraRotationSpeed = 25
```
- Sets how fast the camera can rotate.  
- Can also act as a limit for turret rotation speed.

---

### Weight Type
```
WeightType = Tank
```
Possible values:
- `Tank`:  
  - Colliding with mobs causes *no* self-damage.  
  - Destroys *many* blocks when moving.  
- `Car`:  
  - Colliding with mobs damages *both*.  
  - Destroys *fewer* blocks.  
- `Unknown`: Undefined behavior.

> The type of blocks destroyed can be configured in `mcheli.cfg`.

---

### Weighted Center (Optional)
```
WeightedCenterZ = 0.0
```
- Adjusts the Z-axis center of gravity when the tank tilts to terrain.  
- Not always reliable — use only if the default tilt looks unnatural.

---

### Wheel Contact Points
```
SetWheelPos =  1.75,  -0.24,  4.85, 3.02, 1.44, -1.54, -2.91
```
- Defines ground contact points for alignment and tilt.  
- Parameters: `X, Y, Z1, Z2, Z3...`  
  - `X`: side offset (negative side auto-mirrored).  
  - `Y`: vertical position (recommended **-0.24** for all tanks).  
  - Remaining Z values: longitudinal wheel contact positions.

> The tank adjusts its tilt based on these coordinates.  
> Using Y = -0.24 is **strongly recommended** for correct physics.

---

### Deprecated Settings
- `RotationPitchMax`, `RotationPitchMin` — **do not use**, outdated.

---

## Summary of Recommended Values
| Setting | Recommended | Description |
|----------|--------------|--------------|
| `DefaultFreelook` | `true` | Enable free look on entry |
| `OnGroundPitchFactor` | `1.5–2.5` | Adjusts pitch speed to terrain |
| `OnGroundRollFactor` | `1.0–1.5` | Adjusts roll speed to terrain |
| `CameraRotationSpeed` | `20–30` | Controls turret/camera rotation speed |
| `WeightType` | `Tank` | Ensures correct collision and block destruction |
| `WeightedCenterZ` | `0.0` | Default center of gravity |
| `SetWheelPos` | `Y = -0.24` | Required for ground contact accuracy |

---

### Notes
- The tank section inherits **all general vehicle parameters** (movement, seats, HUD, etc.) from the common settings.  
- These parameters only control *tank-specific physics* such as tilting, weight handling, and turret rotation.

