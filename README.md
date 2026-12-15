# Project X

**An autonomous high-speed drone that plans its own mission, takes off, flies, and lands without a pilot, and picks the best route by itself.**
Long-term targets: 300 km/h+ and the ability to track and intercept a moving aerial target.

> **Status: concept phase.** There is no code or hardware in this repository yet. This page describes what the drone should be able to do and how we plan to get there.

---

## What it should be able to do

| Capability | What that means |
|---|---|
| **Plan** | Given a goal ("reach point B", "survey this area", "follow that target"), build a mission on its own: waypoints, altitude, speed, and a fallback for every phase. |
| **Choose the best route** | Weigh flight time, battery, wind, obstacles, no-fly zones and terrain, and pick the cheapest safe route. Re-plan in flight when something changes. |
| **Take off** | Pre-flight checks (sensors, GNSS fix, battery, geofence loaded), arm, and climb to a safe altitude without any input. |
| **Fly** | Follow the planned trajectory, hold position in wind, avoid obstacles it did not know about, and keep a safe battery margin for the way back. |
| **Land** | Land on its own, on a marked pad with centimetre precision, or at the safest reachable spot if the pad is not available. |
| **Stay safe** | Geofence, return-to-home on lost link or low battery, a manual override that always wins, and a kill switch. |
| **Go fast** | An airframe and control loop built for 300 km/h+, with a latency budget that keeps the drone controllable at that speed. |
| **Track and intercept** | Later phase: detect a moving aerial target, keep it tracked, and plan a trajectory that catches up with it. |

Detailed requirements with acceptance criteria: [`docs/requirements.md`](docs/requirements.md).

## How it should work

```mermaid
flowchart LR
    G[Goal / mission request] --> MP[Mission planner]
    MP --> RP[Route planner<br/>3D cost map, A* / RRT*]
    RP --> TG[Trajectory generator<br/>smooth, speed-limited]
    TG --> FC[Flight controller<br/>PX4]
    FC --> M[Motors]
    S[Sensors<br/>IMU, GNSS, barometer,<br/>camera, rangefinder] --> SE[State estimation]
    SE --> FC
    SE --> RP
    P[Perception<br/>obstacles, landing pad, target] --> RP
    SF[Safety monitor<br/>geofence, battery, link] -. can override .-> FC
    GS[Ground station] <-. telemetry / override .-> FC
```

The same split we used in [TwinFloor](https://github.com/TomLeon-Code/twinfloor): a **slow loop** decides *where* to go (mission and route planning, a few times per second), and a **fast loop** decides *how* to move (flight control, hundreds of times per second). Planning can be clever; the fast loop and the safety monitor stay simple and predictable.

### Flight phases

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Preflight: mission received
    Preflight --> Takeoff: all checks passed
    Preflight --> Idle: check failed
    Takeoff --> Cruise
    Cruise --> Replan: obstacle, wind, no-fly zone, new goal
    Replan --> Cruise
    Cruise --> Approach: near destination
    Approach --> Land
    Land --> [*]
    Cruise --> ReturnHome: low battery / lost link
    Approach --> ReturnHome: pad blocked
    ReturnHome --> Land
```

### Choosing the best route

1. **Cost map:** the airspace around the drone as a 3D grid. Every cell gets a cost: obstacles and no-fly zones are forbidden, headwind and climbing cost energy, proximity to buildings costs safety margin.
2. **Search:** A* on the grid for known areas, sampling-based planners (RRT*) for large or open spaces. The cost of a route = flight time + energy + risk, with weights per mission (fast, efficient or careful).
3. **Smoothing:** turn the path into a flyable trajectory that respects the drone's speed, acceleration and turn limits.
4. **Re-planning:** while flying, check the route against new sensor data and re-plan when it is no longer the best or no longer safe. There must always be enough battery left for a safe landing.

## Planned tech stack

| Area | Tools |
|---|---|
| Flight control | [PX4 Autopilot](https://px4.io), MAVLink / MAVSDK |
| Autonomy software | ROS 2, Python and C++ |
| Simulation | Gazebo with PX4 software-in-the-loop (SITL) |
| Perception | OpenCV, fiducial markers for precision landing, later a learned detector |
| Hardware (later) | Companion computer (e.g. Raspberry Pi 5 / Jetson), custom high-speed airframe |

## Roadmap

- [ ] **Phase 0: concept and research.** Requirements, architecture, tech choices, regulations. *(now)*
- [ ] **Phase 1: autonomy in simulation.** PX4 SITL + Gazebo: autonomous takeoff, waypoint mission, landing, return-to-home.
- [ ] **Phase 2: route planner.** 3D cost map, A* / RRT*, trajectory smoothing, in-flight re-planning, scored on time and energy against a straight-line baseline.
- [ ] **Phase 3: first hardware.** Off-the-shelf quadcopter with a companion computer, the Phase 1 and 2 software at low speed, on an approved test site.
- [ ] **Phase 4: perception.** Obstacle detection and precision landing on a marker.
- [ ] **Phase 5: high speed.** Aerodynamic airframe, motor and battery sizing, control tuning and latency budget for 300 km/h+.
- [ ] **Phase 6: tracking and intercept.** Detect and track a moving target, plan intercept trajectories, first in simulation.

## Safety and regulations

Everything is developed and tested in **simulation first**. Real flights only happen within the rules for unmanned aircraft (EU Regulation 2019/947, in Germany supervised by the Luftfahrt-Bundesamt), on approved sites, with a geofence, a manual override and a kill switch. Flights beyond the open category (high speed, high mass, beyond visual line of sight) need the corresponding authorisation before they happen.

## Planned repository structure

```
docs/          requirements, architecture decisions, research notes
sim/           Gazebo worlds, PX4 SITL launch files
planning/      mission planner, cost map, route planner, trajectory generation
flight/        PX4 / MAVSDK interface, flight phase state machine, failsafes
perception/    obstacle detection, landing pad and target tracking
hardware/      airframe, wiring, parts list
```

## Author

Tom Stephan ([@TomLeon-Code](https://github.com/TomLeon-Code)), TUHH Hamburg.
