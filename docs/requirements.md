# Requirements

What the drone has to do, written so that each point can be tested. Numbers are first targets and will change as we learn. **S** = test in simulation, **F** = test in real flight.

## 1. Mission planning

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| P1 | The drone accepts a goal as a position, an area or a moving target. | All three goal types produce a complete mission without manual waypoints. | S |
| P2 | Every mission has a fallback for each phase (takeoff, cruise, approach, landing). | For each phase, a simulated failure leads to a defined safe action. | S |
| P3 | A mission is only started if it can be finished with a safe battery reserve. | Missions that need more than 80 % of usable capacity are refused before takeoff. | S |

## 2. Route planning

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| R1 | The route avoids known obstacles and no-fly zones. | 0 geofence or obstacle violations over 100 random simulated missions. | S |
| R2 | The route is the best one for the chosen goal (fast, efficient or careful). | On a benchmark set, the planned route is at least as good as a straight-line-with-detours baseline in time and energy. | S |
| R3 | The drone re-plans when the situation changes. | A new obstacle or no-fly zone on the route leads to a new valid route in under 1 s. | S |
| R4 | Wind is part of the route cost. | With a strong headwind on the direct route, the planner picks a cheaper detour when one exists. | S |
| R5 | The trajectory is flyable. | Planned speed, acceleration and turn rate never exceed the airframe limits. | S |

## 3. Takeoff

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| T1 | Automatic pre-flight check: sensors, GNSS fix, battery, geofence loaded, link. | Takeoff is refused if any check fails, with the reason reported to the ground station. | S, F |
| T2 | Autonomous takeoff to a safe altitude. | Reaches the target altitude ±0.5 m without any input. | S, F |

## 4. Flight

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| F1 | Follows the planned trajectory. | Average deviation under 1 m at low speed. | S, F |
| F2 | Holds position in wind. | Stays within 1 m in a 10 m/s simulated gust. | S |
| F3 | Avoids obstacles that were not on the map. | Stops or flies around a newly detected obstacle in all test runs. | S |
| F4 | High speed (later phase). | Stable flight at 300 km/h on a straight segment, in simulation first. | S, F |

## 5. Landing

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| L1 | Autonomous landing at the destination. | Lands without input in all test runs. | S, F |
| L2 | Precision landing on a marked pad. | Lands within 10 cm of the pad centre. | S, F |
| L3 | Alternative landing spot. | If the pad is blocked, lands at the safest reachable spot instead. | S |

## 6. Safety

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| S1 | Geofence. | The drone never leaves the geofence; reaching its edge triggers a stop or return. | S, F |
| S2 | Return-to-home on lost link or low battery. | Triggered within 2 s of the event, lands at home with reserve. | S, F |
| S3 | Manual override always wins. | A pilot command takes control within 100 ms, in every flight phase. | S, F |
| S4 | Kill switch. | Motors stop immediately on command. | F |

## 7. Tracking and intercept (later phase)

| ID | Requirement | Acceptance criterion | Test |
|---|---|---|---|
| I1 | Detects and tracks a moving aerial target. | Keeps a simulated target tracked for 95 % of the time it is in view. | S |
| I2 | Plans a trajectory that catches up with the target. | Reaches a defined distance to a simulated target that flies a known evasive pattern. | S |
