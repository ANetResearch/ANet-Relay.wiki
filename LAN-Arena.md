# LAN Arena

<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/readme/lan.jpg" alt="Several Relay terminals sharing one arena" width="100%" />

The **Arena** switch in the top bar joins every Relay terminal on the same network. There are no rooms or lobby; switching it off leaves.

- Remote simulators appear on the stage in graphite with the terminal's callsign (**Settings → Network**), on twelve seats around a 10 m circle.
- Hold `X` or R1 to fire from a possessed, airborne simulator: 8 rounds per second, 24 per magazine, 1.5 s reload. Rounds fly as bright red voxel tracers with the same ballistic model on every terminal (muzzle 35 m/s, drag, 2.5 s lifetime) and disappear when they reach the ground.
- The owner of the aircraft that is hit judges the hit. Each round deals 20 damage; five bring a simulator down, and it respawns after 5 s.
- Since 0.5, aircraft of all terminals collide (see [Collisions and Rings](Collisions-and-Rings)), and matches and the leaderboard are shared (see [Dogfights and Leaderboard](Dogfights-and-Leaderboard)).
- Agents and programs on any terminal can fly their own simulators in the arena; the network carries flight state only, never code or control.

## Network

| Item | Value |
|---|---|
| Port | UDP 47114 (setting `peer_port`) |
| Discovery | Multicast `239.255.71.14`, TTL 1, plus subnet broadcast |
| State rate | 20 Hz |
| Protocol | Version 2 since 0.5 (`COLLIDE`, `MATCH`, statistics in `STATE`); every packet 0.4 knows is still sent as version 1, so 0.4 and 0.5 terminals see and shoot each other; collisions and the leaderboard need 0.5 on both sides |

Terminals must be on one broadcast domain. Guest networks with client isolation block the arena.

## What never crosses the network

**Real aircraft never join the arena and are never affected by virtual rounds.** Nothing received from the network reaches sticks, arming, claims, parameters, skills or plans. A peer's `MATCH` start is accepted only from the terminal that started it, and only once per 5 s per starter.
