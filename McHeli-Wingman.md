# McHeli Wingman

McHeli Wingman is a gameplay subsystem **built into McHeli CE** (originally the standalone *McHeli-Wingman* addon, now merged into the CE source). It adds AI wingmen, removes the UAV communication-range limit, and provides a marker-block based system for defining airbases and flying fully autonomous missions.

It does **not** change any weapon stats.

> Autonomous flight is **experimental**. Behavior can vary with terrain and aircraft type.

---

## Features

### UAV range extension
The vanilla McHeli UAV comm-range cut-off is removed (configurable). A UAV can be flown arbitrarily far from its station; the station also re-links to its last controlled UAV across world reloads, and the terrain around a distant UAV is streamed to the operating player.

### AI wingmen (CCA)
Assign other McHeli aircraft to fly formation on your aircraft and fight alongside you.

- Formation flight with configurable side / altitude / rear spacing.
- Up to 64 wingmen per leader.
- Coordinated attacks on a designated target, or an auto-attack mode that engages nearby hostiles (uses McHeli's own IFF, `MCH_Multiplay.canAttackEntity`).
- Per-wingman weapon-type filter and min/max attack altitude.
- While you ride the leader, wingmen you ride are kept on heading/throttle via a server→client autopilot sync.

### Marker blocks
A single block (**Marker Block**, in the *MCHeli CE Items* creative tab) that stores geographic data for autonomous flight. Place it, then click to open its config GUI. Shift-click or `/wingman marker type <type>` changes its type.

| Type | Purpose |
|---|---|
| `base` | Base anchor — the parent marker that groups all child markers. |
| `parking` | Parking spot. |
| `runway_a` | Runway end A — takeoff start / landing end. |
| `runway_b` | Runway end B — touchdown zone. |
| `waypoint` | Aerial cruise waypoint. |
| `helipad` | Vertical takeoff/landing pad (helicopters & VTOL). |
| `helipad_b` | Helipad heading reference (nose direction at the pad). |

Right-clicking a `base` marker opens the **Base Config** GUI (taxi routes, child markers, nearby aircraft). Other markers open a simpler ID/type GUI.

### Taxi routes
Defined in the `base` marker's "Taxi Routes" tab — ground paths from a parking spot to a runway (or helipad), with optional waypoint chains for departure and arrival.

### Autonomous flight missions
Dispatch a mission to an aircraft and it runs the whole sequence by itself (you may ride along — throttle and heading are taken over). A 22-state machine drives: taxi → takeoff (rolling, or vertical for heli/VTOL) → climb → cruise via waypoints → on-station attack passes → auto-RTB on low fuel / time limit → land → taxi in → park.

Supported aircraft: fixed-wing, helicopter, VTOL.
Mission types: `CAP`, `CAS`, `STRIKE`, `ESCORT`, `RECON`, `FERRY`.

### Wingman panel
A real-time control GUI opened with the **Open Wingman Panel** keybind (default **Numpad 0**) while riding an aircraft, or with `/wingman gui` for the mission planner.

---

## Commands

All commands are `/wingman <subcommand>`.

### Wingmen
| Command | Description |
|---|---|
| `/wingman follow [uuid]` | Assign the nearest aircraft (or a specific UUID) as a wingman. |
| `/wingman stop` | Dismiss all your wingmen. |
| `/wingman status` | List registered wingmen and their states. |

### Formation
| Command | Description |
|---|---|
| `/wingman dist <side> <alt> <rear>` | Adjust formation spacing at runtime (blocks). |
| `/wingman maxwings <n>` | Max wingmen per aircraft (1–64). |

### Combat
| Command | Description |
|---|---|
| `/wingman engage [uuid]` | Order wingmen to attack a target (or your lock-on if omitted). |
| `/wingman auto` | Switch wingmen to auto-attack mode. |
| `/wingman hold` | Cease attack and return to formation. |
| `/wingman weapon [type\|clear]` | Set the wingmen's weapon-type filter. |
| `/wingman minalt [Y]` | Minimum attack altitude (0 = no floor). |
| `/wingman maxalt [Y]` | Maximum attack altitude (0 = no ceiling). |
| `/wingman alt clear` | Reset altitude limits. |

### UAV
| Command | Description |
|---|---|
| `/wingman spawnuav [type]` | Spawn a UAV in front of you (no args lists available UAV types). |

### Markers
| Command | Description |
|---|---|
| `/wingman marker list` | List all markers in the world. |
| `/wingman marker type <type>` | Set the type of the marker you are looking at. |
| `/wingman marker id <id>` | Set the ID of the marker you are looking at. |

### Missions
| Command | Description |
|---|---|
| `/wingman order dispatch <uuid>` | Dispatch a mission to the specified aircraft. |
| `/wingman order abort [uuid]` | Abort a mission (omit UUID to abort all). |
| `/wingman order status` | Show active mission status. |
| `/wingman order park <uuid>` | Send the aircraft back to its parking spot. |
| `/wingman gui` | Open the mission-planner GUI. |

---

## Configuration

Wingman settings live in the McHeli Forge config under the `uav` and `formation` categories:

| Category / key | Default | Notes |
|---|---|---|
| `uav.controllerRange` | `99999` | UAV comm range in blocks. `-1` = unlimited; values ≥ 30000 are treated as unlimited. |
| `uav.maxDistance` | `99999` | UAV maximum flight distance (blocks). `-1` = unlimited. |
| `uav.forceChunkload` | `false` | Force-load chunks around UAVs (higher server load). |
| `formation.formationSideDist` | `20` | Lateral spacing from the leader (blocks). |
| `formation.formationAltOffset` | `0` | Altitude offset vs. leader (positive = above). |
| `formation.formationRearDist` | `30` | Distance behind the leader (blocks). |
| `formation.maxWingmen` | `10` | Max wingmen per aircraft (1–64). |
| `formation.minAttackAltitude` | `0` | Minimum attack altitude (0 = none). |
| `formation.maxAttackAltitude` | `0` | Maximum attack altitude (0 = none). |

The formation values and `maxWingmen` are also editable at runtime via `/wingman dist`, `/wingman maxwings` and the wingman panel.

---

## Example mission flow

1. Place a `base` marker and child markers (`parking`, `runway_a`, `runway_b`, `waypoint`, …) and give them IDs.
2. Right-click the `base` marker → define a taxi route (parking → runway, with waypoints).
3. Open the planner (`/wingman gui`), pick an aircraft, choose mission type(s) and a target area, and dispatch — or use `/wingman order dispatch <uuid>`.
4. The aircraft taxis out, takes off, cruises to the target, makes its attack passes, then returns, lands and parks.
