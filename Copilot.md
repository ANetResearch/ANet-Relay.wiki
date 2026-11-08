# Copilot

Copilot is the agent built into the desktop app, on [pi](https://github.com/earendil-works/pi). It runs in the app's main process and uses the same API as any other agent: it opens a session named `copilot`, claims the aircraft it is asked to fly and appears in the Agents workspace and the relay timeline.

## Setup

1. Open **Settings → Copilot**.
2. Choose the interface type: `openai-completions` (any OpenAI-compatible endpoint), `anthropic-messages` or `openai-responses`.
3. Enter the base URL, model ID and API key, then **Test connection**.
4. Choose the tool scope: `flight`, `flight+device` or `all` (default).

Open it with the **Copilot** button or `⌘J` / `Ctrl+J`. Copilot is a floating window that stays above other applications without blocking them; drag it anywhere and resize it. Each message carries the aircraft selected in the main window.

## Things to ask

- "Start a six-aircraft free-for-all, four gunners and two rammers."
- "Show the leaderboard by survival."
- "Write a program that holds 1 m on SIM-1 and pass the hover challenge."
- "Duel my hunter against hunter_hard over ten rounds."
- "Switch the interface to Chinese and add two simulators."
- At agent flight level Full: "Take off to 1 m, hover, go forward 1 m and back, turn 45° and land."

## Keys and privacy

The key is stored encrypted in the app data folder (`copilot-secrets.json`, AES-256-GCM with a per-installation key, readable only by your user account) and never returns to the interface. The system keychain is an opt-in setting; Relay never asks for your login password. The endpoint receives only the conversation and tool results.

## Approvals

Every motion command and device write on a real aircraft (take-off, move, land, plans, re-fly, motor tests, calibration, arming, deploying a program and others) shows an approval card; nothing is sent until the operator approves, and 120 s without an answer counts as declined. Writing and testing programs needs no approval. Possession and stop work on Copilot exactly as on any agent.
