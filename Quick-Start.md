# Quick Start

No hardware needed.

1. Start ANet Relay and click **Add sim** at the bottom of the fleet bar. A simulated aircraft appears on the stage.
2. Press **P** to possess it (or hold **Options** on a DualSense). Arm it from the inspector's **Control** tab (or hold **L1 + R1** on a gamepad), raise the throttle with **R**, fly with **W A S D**, turn with **Q E**. Press **P** again to release.
3. Press **G** to fly the ring course with the chase camera.
4. Open **Copilot** (`Ctrl+J` / `⌘J`), set an endpoint and key in **Settings → Copilot**, and ask:

   > Start a six-aircraft free-for-all, four gunners and two rammers.

   Relay adds the simulators, deploys the programs, arms them and the fight begins. See [Dogfights and Leaderboard](Dogfights-and-Leaderboard).

## Let your own agent fly

```sh
git clone https://github.com/ANetResearch/ANet-Relay.git && cd ANet-Relay
python3 sdk/python/examples/hover_sim.py         # claim sim-1, take off, hover, land (agent flight level full)
python3 sdk/python/examples/watch_handback.py    # possess sim-1 in the app, then release it
```

At the default agent flight level, **Sticks only**, agents fly with sticks or deploy an onboard program; high-level skills such as take-off return `sticks_only`. The operator can switch to **Full** in **Settings → Safety → Agent flight level**. See [Agent API](Agent-API).

## Connect a language model over MCP

```sh
claude mcp add anet-relay-app -- python3 /path/to/ANet-Relay/mcp/anet_relay_app_mcp.py --name claude-code-app
```

See [MCP Servers](MCP-Servers) for all three servers.
