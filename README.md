# Network Diagnostics — OpenClaw Skill

> A comprehensive local network diagnostics skill for OpenClaw agents.
> Covers device discovery, connectivity checks, speed testing, port scanning, and automated reports.

---

## What This Skill Does

When loaded by an OpenClaw agent, this skill provides:

| Feature | Description |
|---|---|
| 🖧 Device Discovery | Find all active devices on the LAN |
| 🌐 Connectivity Check | Ping, DNS, and internet reachability |
| 🔍 Port Scanning | Open ports and running services via nmap |
| ⚡ Speed Test | Download/upload bandwidth measurement |
| 📶 Wi-Fi Analysis | Signal strength and nearby networks |
| 🗺️ DNS & Routing | Routing table, DNS diagnostics |
| 📊 Network Report | Full snapshot of network state |

---

## Installation

### Option 1 — Load as OpenClaw Skill

Copy `SKILL.md` into your OpenClaw skills directory:

```bash
cp SKILL.md ~/.hermes/skills/productivity/network-diagnostics/SKILL.md
```

### Option 2 — Quick Setup (all dependencies)

```bash
curl -sL https://raw.githubusercontent.com/appexclaw/lan-toolkit/master/setup.sh | bash
```

---

## Usage

Once loaded, the agent will automatically use this skill when you ask about:

- *"What devices are on my network?"*
- *"Why is my internet slow?"*
- *"Scan my router for open ports"*
- *"Run a full network report"*

---

## Requirements

- `nmap` — port scanning and device discovery
- `curl` — connectivity and speed tests
- `ping` / `traceroute` — latency checks
- `iperf3` *(optional)* — LAN speed testing
- `speedtest-cli` *(optional)* — internet speed test

---

## File Structure

```
network-diagnostics/
├── SKILL.md     ← Main skill file (load this into OpenClaw)
└── README.md    ← This file
```

---

## License

MIT — Free to use, modify, and distribute.
