# Records and Replay

<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/records.png" alt="Records workspace with charts, event and control tracks and a 3D replay" width="100%" />

Every flight is stored in a local SQLite database: telemetry, events, control changes and course results. A record opens as synchronised charts (voltage, altitude, roll and pitch, throttle) with event and control tracks. Play it back in 3D at 1x, 4x or 16x, or export CSV and JSON.

**Re-fly** sends a past flight's control track to an aircraft again (agent flight level Full).

Program traces from challenges and duels replay on the Fly stage instead, with every aircraft, round, hit, collision and explosion. See [Lab, Challenges and Duels](Lab-Challenges-and-Duels).
