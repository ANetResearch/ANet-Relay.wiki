# Flying and Controls

<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/relay.png" alt="Relay timeline after SIM-2 was handed back to an agent" width="100%" />

## Possession and relay

Possessing an aircraft needs no confirmation, because an operator must be able to take over at once. The agent's claim is suspended; on release it resumes and the agent receives `relay_handback`. The relay timeline along the bottom gives every aircraft a lane: white for the operator, grey for an agent, empty when nobody flies it. An aircraft in the air without a controller raises a standing alert. Possession also pauses an onboard program, and releasing never resumes it on its own.

## Controls

| Input | Keyboard | DualSense |
|---|---|---|
| Possess or release | `P` | Options, hold 1 s |
| Throttle and yaw | `R` `F` / `Q` `E` | Left stick |
| Pitch and roll | `W` `S` / `A` `D` | Right stick |
| Arm or disarm (simulators) | inspector, Control tab | L1 + R1, hold 1 s |
| Stop this aircraft | `Esc` | L2 + R2, fully pressed |
| Stop all aircraft | `⌘.` / `Ctrl+.` | – |
| Hover assist (simulators) or altitude hold (real aircraft) | `H` | Triangle |
| Throttle to the hover point | `Z` | – |
| Control feel sharper or gentler | – | D-pad up / down |
| Fire (simulators, arena) | `X`, held | R1, held |
| Ring course | `G` | Square |
| Camera: overview, chase, top | `C` | Touchpad press |
| Command palette | `⌘K` / `Ctrl+K` | – |

**Stop** sets throttle to zero for 50 ms, then requests a disarm. It never changes who controls the aircraft.

## Gamepads and transmitters

Gamepads bind on their own only to simulators; binding one to a real aircraft is always an explicit choice. Up to four gamepads fly four aircraft at once. If a gamepad disconnects, Relay stops its stick stream at once, puts a simulator in the air into loiter and waits three seconds for the same gamepad before releasing the aircraft.

RC transmitters in USB joystick mode (EdgeTX, OpenTX, RadioMaster, Jumper, FrSky, TBS and others) are recognised with an AETR default and an absolute throttle. **Set up mapping** in the controller panel learns axes, directions, centres and end points for any other device and binds switches to hover assist, fire, arm (simulators) and stop. A transmitter sends sticks only once its throttle is lowest, or centred in hold modes.

Three feel presets, **Gentle**, **Standard** and **Sport**, scale tilt, yaw and keyboard reach without changing flight-controller parameters. Mode 1, Mode 2 and per-axis inversion are in **Settings → Controllers**. The driving HUD shows the mode, hover assist, the feel and the throttle actually sent against the hover point.

## Flight actions and sequences

Open the inspector's **Control** tab while possessing an aircraft. **Flight actions** take off to a set height, hover, move by a step, turn and land. **Sequence** holds an editable list of steps (for example take off 1 m, hover 3 s, forward 1 m, back 1 m, turn 45°, land) and flies it in one go; any stick movement takes over and ends it. Without a local position source, moves are timed tilts whose distance is an estimate.

Without a position source the sequence flies on the throttle stick in altitude hold. The **Throttle** panel under the steps sets the two sticks it uses: **Climb** (default 72 %) lifts the aircraft off and climbs, **Hold** (default 50 %) holds the height. Raise Climb when the aircraft does not lift off and Hold when it sinks while hovering; a change applies at once, also while the sequence flies. While the aircraft is armed the panel shows the height, climb rate, throttle stick and motor output.

## Ring course

<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/course.png" alt="Chase camera approaching ring 3 of the cage loop" width="100%" />

Courses `cage-loop`, `slalom` and `climb` time every split. Rings are solid tori since 0.5: a pass counts only when the whole aircraft clears the tube; a scrape still counts and is reported as `ring_touch`; a fast hit crashes. Real aircraft fly the virtual rings when they report a local position at 5 Hz or more.
