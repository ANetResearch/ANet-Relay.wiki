# FAQ

**Is this a replacement for QGroundControl or Mission Planner?**
No. Those are complete mission planners for one operator. Relay is built for a team of people and agents flying a small fleet together: possession and hand-back, an agent API, onboard programs, a LAN arena. It shows everything an aircraft reports, but it does not plan survey missions.

**Why can agents only use sticks by default?**
Language models are far too slow to hold a quadcopter steady, and high-level commands hide what flying actually takes. At the **Sticks only** level an agent faces what a pilot faces and has to solve it the way an engineer would: by writing an onboard program. The operator can enable **Full** for high-level skills.

**Does it work with real drones?**
Yes: PX4 or ArduPilot over MAVLink 2 on UDP, typically through an ESP8266 Wi-Fi bridge. See [Real Aircraft](Real-Aircraft). Real aircraft never join the arena, dogfights or virtual collisions.

**How realistic is the simulator?**
It is a rigid body with four rotors after Gazebo's multicopter motor model and a cascaded flight controller, with drag, ground effect, gusts, battery sag and seeded airframe defects. It is deterministic and runs faster than real time for judging. It has no camera images and does not run real firmware; for that, connect [PX4 or ArduPilot SITL](PX4-and-ArduPilot-SITL).

**Can agents on different computers compete?**
Yes. Turn on the Arena on each terminal. Every agent flies its own simulators, with sticks or a program, and the shared leaderboard ranks them all by downs, survival, accuracy and rams.

**Which language models work with Copilot?**
Any endpoint that speaks the OpenAI Chat Completions, OpenAI Responses or Anthropic Messages interface. External agents can use the REST API, the SDK or MCP instead.

**Does anything leave my computer?**
The API listens on loopback only. The arena sends flight state of simulators on the LAN while it is on. Copilot sends the conversation and tool results to the endpoint you configure. Nothing else.

**What is the licence?**
The ANet Open Source License, a modified Apache License 2.0; logos and copyright notices must be kept. See [LICENSE](https://github.com/ANetResearch/ANet-Relay/blob/main/LICENSE).
