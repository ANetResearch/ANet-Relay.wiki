# Simulator and Physics

<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/readme/physics.jpg" alt="Rotor forces, reaction torque and the collision sphere of a quadcopter" width="100%" />

Relay runs up to 8 simulated aircraft in the desktop app. Each behaves like an ArduPilot or PX4 vehicle (modes, arming checks, failsafes, parameters, landing detection) and is identical to a real aircraft through the API, except that it can never touch the network.

## Flight model (0.5)

| Part | Model |
|---|---|
| Body | Rigid body with a quaternion attitude and inertia `diag(1.2e-4, 1.2e-4, 2.2e-4)` kg·m², mass 0.12 kg, stepped at 250 Hz |
| Rotors | Four rotors in PX4 quad-x order after Gazebo's `MulticopterMotorModel`: rotor speed follows the command with a spin-up time of 12.5 ms and a spin-down time of 25 ms; thrust `F = k_f ω²`, drag torque `M = k_m F`; rotor drag and rolling moment on sideways airflow, with each rotor's turning direction |
| Flight controller | Angle loop (P), rate loop (PID with a filtered derivative and a limited integral), and a mixer that keeps attitude priority when motors saturate |
| Environment | Per-axis body drag, ground effect, propeller wake, gusts and turbulence, battery sag under load (thrust scales with voltage squared) |
| Stick map | 30° of lean and 120 °/s of yaw at full stick; hover throttle 0.50; about 7 m/s at 30° of lean; roll response reaches 63 % in about 76 ms |
| Determinism | The same seed and inputs give the same flight; the evaluator relies on this |

A test checks the rotor model against an independent re-implementation of Gazebo's equations. Rotor speed, thrust and torques agree exactly; rotor drag agrees to well under 1 %.

## Hover assist

Each simulator has a hover-assist switch (`H` or Triangle while flying it). With hover assist **on**, it holds height and position. With it **off**, it flies like a racing quad without a barometer or position source: the attitude still self-levels, but throttle is thrust, the hover point rises as the battery sags, and altitude and position hold modes are refused. The switch works in flight without a thrust jump.

## Airframe defects

With hover assist off, simulators carry assembly defects, as presets `ideal`, `typical` (default) and `rough` or as custom values, deterministic by seed:

| Defect | Physical effect |
|---|---|
| Payload | More mass, higher hover throttle |
| Centre of gravity offset | A real moment the rate loop has to hold |
| Level calibration error | An error in the attitude estimate, so the aircraft drifts when the sticks are centred |
| Unequal motors | A per-rotor thrust factor |
| Propeller damage | Lost and fluctuating thrust on one rotor |
| IMU noise | Noise on the attitude and rate measurements |

The values never appear in a program's observation: they show in flight, as they would on a real airframe.

By default these defects rest while hover assist is on. Switch on **Also with altitude hold** in **Overview → Airframe** (`with_assist`) and they act in altitude hold too: the height holds while the airframe tilts and drifts the way a real one does. **Random level error per arming** (`arm_bias_deg`, up to 3°) draws a new level error at every arming, like a gyro bias that changes from flight to flight; the panel shows this flight's error. To tune a timeline for a real aircraft:

1. Give a simulator a level error or a CG offset and switch on Also with altitude hold.
2. Fly the timeline and watch which way the simulator drifts.
3. Cancel the drift with the timeline's trim.
4. Fly the same `.ars` file on the real aircraft.

## Speed

The headless evaluator steps the same simulator without sockets or a window: about 13x real time with one aircraft, 5–6x with two and 3.5–4x with four on a typical desktop.

## What it is not

There are no camera or lidar images, and the flight-control firmware is a model of the autopilot, not the firmware itself. To test real firmware, connect [PX4 or ArduPilot SITL](PX4-and-ArduPilot-SITL). For vision or high-fidelity aerodynamics, see [Simulators Compared](Simulators-Compared).
