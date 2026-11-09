# Firmware Twins and HITL

Since 0.5.4 Relay runs the **official PX4 and ArduPilot firmware** itself. A firmware twin is the desktop (SITL) build
of the same firmware version as a real aircraft, loaded with that aircraft's parameters, flying against Relay's
physics in lockstep. Hardware in the loop (HITL) goes one step further and runs Relay's physics against the real PX4
flight controller on the desk.

| Engine | Flight code | Physics | Hardware |
|---|---|---|---|
| Fast simulator | Relay's model of the autopilot | Relay | None |
| Firmware twin (SITL) | Official firmware binary, real aircraft's version and parameters | Relay | None |
| Hardware in the loop | The real flight controller | Relay | PX4 board on USB, propellers removed |

To the rest of Relay a twin is a simulator: claims, sticks, skills, plans, timelines, programs, the stage and the arena
work unchanged, with the firmware's own control loop, arming checks and failsafes. Two things are refused on a twin:
the hover-assist switch (the firmware decides) and choosing a twin explicitly for a dogfight.

## Autopilot packs

The installer carries the firmware as runtime packs, so nothing is downloaded at run time:

| Family | Versions | Platforms |
|---|---|---|
| ArduCopter | 4.7.2, 4.6.3, 4.5.7, 4.4.4, 4.3.8 | Linux x64, macOS Apple Silicon and Intel, Windows x64 |
| PX4 | 1.17.0, 1.16.2, 1.15.4, 1.14.4 | Linux x64, macOS Apple Silicon and Intel |

Packs are 1.7 to 2.6 MB compressed (Windows ArduCopter packs about 4.4 MB with their Cygwin DLLs), 16 to 22 MB per
installer. **Settings → Autopilot packs** lists them with version, git hash, platform, size, origin and licence, and
imports further packs from a local file. Every pack is built from the upstream release tag; the firmware's flight code
is unchanged. Its network sockets bind 127.0.0.1 only, so a twin never listens beyond the computer and the operating
system does not ask for a firewall exception. Format and build: [runtime packs](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/autopilot-packs.md).

## From a real aircraft to its twin

1. Connect the real aircraft. The inspector's **Overview → Firmware** block shows the firmware family, version, git
   hash and board once the aircraft has reported them, and ranks the installed packs:

   | Match | Meaning |
   |---|---|
   | Exact | Same version and same git hash |
   | Version | Same version number, different build |
   | Series | Same major.minor series |
   | Nearest | Closest installed version of the same firmware, with a warning |

2. **Generate twin profile** captures the whole parameter table once it has been received. Calibration values,
   device ids, serial-port and other hardware-specific parameters stay out of the twin; the profile lists each with
   its reason. The frame (mass, wheelbase, propeller, battery) is guessed from the parameters and can be edited.
3. **Start twin** adds a simulator that boots the matching pack with the profile. The twin hovers at the same throttle
   as the real aircraft (ArduPilot `MOT_THST_HOVER`, PX4 `MPC_THR_HOVER`).

Without a real aircraft, **Add simulator → Firmware twin** starts any pack with its default parameters and a baseline
tuned to hover out of the box.

The twin inspector shows the engine badge (for example *Firmware twin ArduCopter 4.6.3 · exact match*), the process
state, applied, excluded and forced parameters, the frame editor, lockstep statistics and **Recapture parameters from the
aircraft**. **Reset simulator** restarts the firmware with the same profile.

## Frames

Presets `micro-120` (the default, the same airframe as earlier releases), `small-250` and `large-450`, each with
adjustable mass, wheelbase, propeller size, cells and capacity. A frame applies to fast simulators and twins alike and
can be changed while the aircraft is disarmed on the ground.

## Hardware in the loop (PX4)

HITL needs a PX4 flight controller on a **USB serial link** (Connect… → USB serial). Wi-Fi telemetry cannot carry the
sensor stream. ArduPilot removed HIL support, so for ArduPilot Relay explains why and recommends a firmware twin.

The inspector's **Hardware in the loop** dialog walks through each step and shows its state:

1. **Confirm**: remove the propellers, type `HITL`. The aircraft must be disarmed and possessed by the operator.
2. **Backup**: every parameter is saved to `hitl-backups/` in Relay's data directory.
3. **Write and reboot**: only `SYS_HITL = 1` and `SYS_AUTOSTART = 1001` (HIL quadcopter X) change; the board reboots.
4. **Run**: Relay sends sensor data at 250 Hz and GPS at 10 Hz from its physics and steps the physics with the
   firmware's actuator outputs. The motors stay locked by the firmware. Fly it like any aircraft; the stage shows the
   simulated pose.
5. **Restore and verify**: the changed parameters are written back, the board reboots, and every parameter is read
   again and compared with the backup. Flight-time counters and the flight UUID change on their own and are listed
   separately; any other difference is reported and the backup file is kept.

Any failure enters the restore. If Relay quits during a session, the parameters are restored automatically the next
time the board connects over USB, once it is disarmed.

HITL has been tested against a scripted PX4 board on a pseudo-terminal; the full flow on a real board will be
verified on the larger PX4 aircraft.

## Agents

Copilot and the flight MCP server: `relay_autopilots_list`, `relay_firmware_identify`, `relay_twin_profiles_list`,
`relay_twin_profile_get`, `relay_twin_profile_capture`, `relay_twin_start`, `relay_twin_status`, `relay_sim_frame`.
Copilot and the application MCP server add `relay_hitl` and `relay_serial_ports`. Every HITL start and stop asks the
operator, also while **Allow all** is on. The SDK has the same calls (`autopilots()`, `firmware()`,
`capture_twin_profile()`, `start_twin()`, `hitl()` and others). Details: [Agent API](Agent-API).

## Limits

- The firmware is real; the aerodynamics and motors are Relay's model. A twin is as close to the aircraft as its frame
  values (mass, wheelbase, thrust, inertia).
- Twins run at about real time; up to 8 at once are recommended. Each twin is one firmware process.
- The loopback link does not reproduce the delay and loss of an ESP8266 telemetry bridge.
- PX4 twins are not available on Windows. HITL is PX4 only and needs USB.
- PX4 ramps its take-off in altitude hold over `MPC_TKO_RAMP_T`, so a short throttle push climbs less than on
  ArduPilot. This is firmware behaviour.

To run your own external SITL (for example with Gazebo) instead, see [PX4 and ArduPilot SITL](PX4-and-ArduPilot-SITL).
