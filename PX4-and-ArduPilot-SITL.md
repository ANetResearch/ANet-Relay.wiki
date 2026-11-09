# PX4 and ArduPilot SITL

Run the real autopilot firmware in software-in-the-loop and fly it through Relay.

> Since 0.5.4 Relay ships the official PX4 and ArduPilot SITL firmware and runs it against its own physics as a
> **firmware twin** of a real aircraft, with no toolchain to install: see [Firmware Twins and HITL](Firmware-Twins-and-HITL).
> This page covers connecting a SITL setup of your own, for example with Gazebo.

Relay listens for MAVLink 2 on UDP 14550 (setting `listen_port`) and treats every source address that sends a
heartbeat as an aircraft. A SITL instance is therefore an ordinary MAVLink aircraft to Relay: no code changes and no
plug-in. Points to know first:

- Relay ignores the loopback address unless it starts with `RELAY_ALLOW_LOOPBACK=1`. For SITL on the same computer,
  start the desktop app or the backend with that variable (for example
  `RELAY_ALLOW_LOOPBACK=1 .venv/bin/python -m relay --dev`).
- Relay tells aircraft apart by source address: run one SITL instance per address (another computer, a virtual
  machine or a container with its own address) to fly several.
- A SITL aircraft is a **real aircraft** to Relay (`real-<address>`), not a Relay simulator: arming needs
  `confirm: "ARM"`, the preflight list applies, and it never joins the arena, matches or dogfights.
- The stick path uses MAVLink manual control and RC override as with a real aircraft; the preflight list shows any
  parameter that blocks it (ArduPilot `SYSID_MYGCS` / `MAV_GCS_SYSID` and `RC_OVERRIDE_TIME`, PX4
  `COM_RC_IN_MODE` 1 to 3).

### PX4 SITL with Gazebo

1. Install the PX4 toolchain and Gazebo Harmonic as the PX4 guide describes (Ubuntu 22.04 or 24.04), then build and
   start: `cd PX4-Autopilot && make px4_sitl gz_x500`.
2. PX4 sends its ground-station link to UDP 14550 on the same computer. With Relay on that computer and
   `RELAY_ALLOW_LOOPBACK=1`, the aircraft appears in the fleet within a few seconds.
3. With Relay on another computer, add a link to it in the PX4 shell (`pxh>`):
   `mavlink start -u 14560 -o 14550 -t <relay-ip> -r 400000`, or forward UDP 14550 with mavlink-router.
4. If the preflight list reports that MAVLink input is not allowed: `param set COM_RC_IN_MODE 1`.

### ArduPilot SITL

1. Set up the ArduPilot build environment (`Tools/environment_install/install-prereqs-ubuntu.sh`), then start a copter:
   `cd ardupilot && Tools/autotest/sim_vehicle.py -v ArduCopter --console --map`.
2. MAVProxy forwards the vehicle to UDP 127.0.0.1:14550; with Relay on the same computer and
   `RELAY_ALLOW_LOOPBACK=1` it appears in the fleet.
3. With Relay on another computer, add an output: `sim_vehicle.py -v ArduCopter --out=udp:<relay-ip>:14550`.
4. For Gazebo as the physics backend, install the `ardupilot_gazebo` plug-in, start `gz sim -r iris_runway.sdf`
   and then `sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON`; Relay connects the same way.

Then fly as with any aircraft: claim it, arm with confirmation, take off with a skill or the sticks, and land. For
programs, challenges and the arena, use Relay's own simulators.

The same content, versioned with the code, is in the [simulation guide](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/simulation.md).
