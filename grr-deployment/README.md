# GRR Rapid Response — Containerized Deployment & DFIR Lab

**Type:** Academic project, OFPPT SIEM/DFIR module — team of 3, which I led as team lead
**Scope:** deploy GRR Rapid Response in a virtualized lab and run remote forensic investigations against a registered endpoint.
**My role:** I personally built and ran the deployment and the investigations below — the infrastructure, the Docker Compose stack, the client enrollment, and all six Flows. As team lead, I also directed how the findings were presented by the rest of the team.

GRR (Google Rapid Response) is a remote-forensics / DFIR platform: an analyst selects a registered endpoint, launches a targeted "Flow," and reviews what comes back. It is **not** a SIEM — it doesn't do continuous multi-host log ingestion or correlation, and the lab explicitly scoped that out rather than conflating the two.

---

## Architecture

7-container Docker Compose stack:

| Container | Role |
|---|---|
| `grr-admin-ui` | Analyst-facing Web UI (port 8000) |
| `grr-worker` | Executes Flows |
| `grr-fleetspeak-frontend` | GRR ↔ Fleetspeak integration |
| `fleetspeak-frontend` | Client-facing Fleetspeak frontend |
| `fleetspeak-admin` | Fleetspeak client/endpoint management |
| `grr-client` | Fleetspeak-enrolled Ubuntu 22.04 test endpoint |
| `grr-db` | MySQL 8.4 — persistence |

**Topology:** a Debian host runs VirtualBox with an Ubuntu Server 22.04 VM (`192.168.56.102`); all GRR services and the test client run inside Docker Compose on that VM. The analyst reaches the Web UI over HTTP (`192.168.56.102:8000`) from the Debian host's browser; MySQL (`3306`) stays internal to the Docker network, never published to the host.

## Installation

1. Provisioned the Ubuntu Server 22.04 VM, SSH access.
2. Installed Docker Engine, Docker Compose plugin, Git.
3. Pulled the GRR project repo onto the VM.
4. Brought up the stack via a single `compose.yaml`:
   ```bash
   docker compose up -d
   docker compose ps   # verify container health
   ```

## Validation

- Web UI reachable at `192.168.56.102:8000` from the Debian host.
- Test client (`172.18.0.8`, Ubuntu 22.04, Linux 5.15.0-202-generic) enrolled via Fleetspeak and shown **Online** in the GRR client list.
- Confirmed the full command path works end to end: analyst action in the Web UI → GRR worker → Fleetspeak → client → results persisted back through MySQL.

## Investigations performed

Six manual Flows I ran and completed against the enrolled client:

| Flow | Result |
|---|---|
| `Interrogate` | 1 `ClientSnapshot` — OS/kernel (Ubuntu 22.04, Linux 5.15), hostname, architecture (x86_64), network interfaces, memory (~4.1 GB), disk (37.2 GiB / 20.3 GiB free) |
| `ListProcesses` | 3 processes returned, e.g. `fleetspeak-client` running as `root` |
| `Netstat` | 1 connection: `172.18.0.8:50354 → 172.18.0.5:4443`, state `ESTABLISHED`, owned by PID 1 (`fleetspeak-client`) |
| `ListDirectory` (`/var/log`) | 8 entries with size/timestamp metadata (`dpkg.log`, `lastlog`, `wtmp`, `btmp`, etc.) |
| `ArtifactCollectorFlow` (auth/audit/systemd/syslog) | `SUCCESS`, but **0 files found** — the minimal test container simply doesn't populate those log paths |
| `ArtifactCollectorFlow` (package/utmp/lastlog artifacts) | `SUCCESS`, 5 `StatEntry` results returned |

## Limitations observed (reported honestly, not glossed over)

- An empty client search initially showed 0 results; a `.` wildcard search was needed to list the enrolled client — a UI quirk, not a deployment bug.
- Flows auto-triggered by `GRRWorker` are filed under "robot" flows and don't show in the default "human flows" view — only manually-launched Flows do.
- Several standard Linux log artifacts (auth, audit, systemd journal, syslog) returned `SUCCESS` with zero matching files, because the test container is a minimal image that doesn't generate those logs — a property of the test endpoint, not a tool or deployment failure.
- This lab validates GRR as a DFIR / on-demand investigation tool. It is explicitly **not** a SIEM: no continuous ingestion, no cross-host correlation, no alerting rules were configured, and none of that was in scope.

## Possible extensions

- Enroll a second real Linux VM and a Windows endpoint to compare artifact availability across platforms.
- Target endpoints with full logging enabled to validate the log-collection artifacts that returned empty here.
- Feed GRR's output into OpenSearch (evaluated separately as a SIEM candidate) for actual multi-host correlation.
