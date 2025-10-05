# MCHeli Plane Configuration Reference (English Translation)

## Plane / Fighter Aircraft Configuration

> Applies to files like:  
> `planes/abc.txt`, `models/planes/abc.obj`, `textures/planes/abc.png`, `textures/items/abc.png`  
> (All file names must be lowercase.)

---

### Required Files
To add a new **fighter aircraft**, prepare these four files (all lowercase):
- `planes/` → configuration file (`abc.txt`)
- `models/planes/` → model file (`abc.obj`)
- `textures/planes/` → texture (`abc.png`)
- `textures/items/` → item icon (`abc.png`)

---

### Rotors (for VTOL or special aircraft)
```
AddPartRotor = X, Y, Z, AxisX, AxisY, AxisZ, Angle(-180~180)
```
- Adds a **rotor** (non-spinning unless VTOL mode is active).  
- Used mainly by VTOL aircraft (e.g., Osprey).  
- Model name format: `aircraftname_rotor?.obj`

---

### Blades (paired with AddPartRotor)
```
AddBlade = BladeCount, AngleBetweenBlades, X, Y, Z, AxisX, AxisY, AxisZ
```
- Must follow an `AddPartRotor` entry.  
- Defines the blades attached to that rotor.  
- Model name format: `aircraftname_blade?.obj`

---

### Foldable Wings
```
AddPartWing = X, Y, Z, AxisX, AxisY, AxisZ, Angle(0~180)
```
- Adds **foldable main wings**.  
- Model file: `aircraftname_wing?.obj`

#### Wing Pylons (attach to foldable wings)
```
AddPartPylon = X, Y, Z, AxisX, AxisY, AxisZ, Angle(0~180)
```
- Adds pylons that fold together with the wing.  
- Model file: `aircraftname_wing?_pylon?.obj`  
- Must follow a corresponding `AddPartWing`.

**Example:**
```
AddPartWing  =  1.50, 2.50, -4.57,  0, 1, 0, 35   → model: aircraft_wing0.obj
AddPartPylon =  6.69, 2.50, -7.18,  0,-1,0, 35   → model: aircraft_wing0_pylon0.obj
AddPartPylon =  3.92, 2.50, -6.34,  0,-1,0, 35   → model: aircraft_wing0_pylon1.obj
```

---

### Ground Pivot Turn
```
PivotTurnThrottle = 0.0
```
- Sets movement offset when rotating on the ground.  
- `0.0` = turn in place (tank-style).  
- Positive values cause slight forward/backward drift while turning.  
  - `0` → neutral steering  
  - `>0` → regular steering

---

### Reverse Thrust
```
EnableBack = true
```
- Enables reverse movement while on the ground.

---

### Variable-Sweep Wing System
```
VariableSweepWing = true
SweepWingSpeed = 1.2
```
- Enables variable-sweep (folding) wings mid-flight.  
- Works only if `AddPartWing` is defined.  
- `VariableSweepWing = true` → folding available during flight.  
- `SweepWingSpeed` controls folding speed.

---

### Jet Nozzles
```
AddPartNozzle = X, Y, Z, AxisX, AxisY, AxisZ, Angle(0~180)
```
- Adds **engine nozzles** for thrust visuals.  
- Smokes/effects appear when throttle increases.  
- Model: `aircraftname_nozzle?.obj`  
- In VTOL mode, the nozzles rotate.  
- Smoke size and density depend on `ParticlesScale`.

---

### VTOL (Vertical Takeoff and Landing)
```
EnableVtol = true
DefaultVtol = true
VtolYaw = 0.3
VtolPitch = 0.3
```
- `EnableVtol`: Enables VTOL functionality.  
- `DefaultVtol`: When true, aircraft starts on ground in VTOL mode.  
- `VtolYaw`: Turning speed in VTOL mode.  
- `VtolPitch`: Pitch rotation speed in VTOL mode.

---

### Ejection Seats
```
EnableEjectionSeat = true
```
- Enables ejection seat system.  
- Adds ejection controls to GUI.  
- Supports one ejection seat per crew position.

---

### Water Surface Effects
```
AddParticleSplash = X, Y, Z, Count, Size, Speed, Duration, Upward, Gravity
```
- Creates water splash effects when moving over water.  
- Example:
```
AddParticleSplash  = 1.0, 0.97, 13.19, 3, 9.0, 1.1, 20, 0.30, -0.03
```
> Works even if `EnableSeaSurfaceParticle` is false.

---

### Sea Surface Particles
```
EnableSeaSurfaceParticle = true
```
- Toggles wave/spray effects while flying low over water.  
- Particle range and size depend on `ParticlesScale`.  
- Independent from `AddParticleSplash`.

---

## Summary of Recommended Values
| Setting | Recommended | Description |
|----------|--------------|-------------|
| `VariableSweepWing` | `true` | Enable folding wings in air |
| `SweepWingSpeed` | `1.0–1.5` | Controls folding transition speed |
| `EnableVtol` | `true` | Enable vertical takeoff/landing |
| `DefaultVtol` | `true` | Start in VTOL mode on ground |
| `VtolYaw` | `0.3` | VTOL rotation (yaw) |
| `VtolPitch` | `0.3` | VTOL pitch response |
| `EnableEjectionSeat` | `true` | Adds ejection seats to cockpit |
| `EnableSeaSurfaceParticle` | `true` | Enables water spray effects |

---

### Notes
- Plane configs inherit all **common aircraft parameters** (speed, camera, seats, weapons, etc.) from the general settings.  
- These additional options mainly cover **wing mechanics, VTOL behavior, and particle effects** unique to aircraft.
