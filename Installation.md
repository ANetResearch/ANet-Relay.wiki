# Installation

Download the package for your platform from the [latest release](https://github.com/ANetResearch/ANet-Relay/releases/latest).

| Platform | File | Notes |
|---|---|---|
| macOS, Apple silicon | `ANet-Relay-<version>-mac-arm64.dmg` or `.zip` | Signed with a Developer ID and notarized: drag to Applications and open |
| macOS, Intel | `ANet-Relay-<version>-mac-x64.dmg` or `.zip` | Same |
| Linux x64 | `ANet-Relay-<version>-linux-x64.AppImage` or `.tar.gz` | `chmod +x` the AppImage; it needs FUSE 2 (`libfuse2` on Ubuntu 22.04 and later), or use the tarball |
| Windows x64 | `ANet-Relay-<version>-win-x64.exe` | Not code-signed yet: when SmartScreen warns, choose More info, then Run anyway |

Verify each download against `SHA256SUMS.txt` in the release:

```sh
shasum -a 256 -c SHA256SUMS.txt --ignore-missing     # macOS
sha256sum -c SHA256SUMS.txt --ignore-missing         # Linux
```

The application bundles its backend. Python and Node are needed only for the SDK examples, the MCP servers (Python 3 standard library) and building from source.

## What runs where

| Part | Address |
|---|---|
| Backend API | `http://127.0.0.1:8765/api/v1` (first free port from 8765 to 8775), loopback only |
| MAVLink | UDP 14550 on every interface |
| LAN arena | UDP 47114, multicast `239.255.71.14` with TTL 1 plus subnet broadcast, only while the Arena switch is on |
| Data | The application data folder: settings, flight records (SQLite), programs, logs and the Copilot key file |

## First launch

The first launch of each version plays a short opening film while the backend starts. Any key, click or controller button skips it. **Settings → General → Opening sequence** sets Full, Short or Minimal. Next: [Quick Start](Quick-Start).
