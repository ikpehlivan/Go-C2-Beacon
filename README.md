<p align="center">
  <img src="assets/logo.png" width="220" alt="Go-C2-Beacon">
</p>

<h1 align="center">Go-C2-Beacon</h1>

<p align="center">
  Minimal HTTP/S beacon and listener prototype in Go for studying check-in cadences,
  jitter, and AES-256-GCM payload encryption in isolated lab environments.
  <br><b>Split into a shared crypto package, a listener, and a beacon agent.</b>
</p>

<p align="center">
  <img alt="go" src="https://img.shields.io/badge/go-1.20%2B-00ADD8">
  <img alt="layout" src="https://img.shields.io/badge/packages-agent%20%7C%20server%20%7C%20common-informational">
  <img alt="crypto" src="https://img.shields.io/badge/crypto-AES--256--GCM-blue">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-lightgrey">
</p>

---

## What it is

`Go-C2-Beacon` is a compact Go prototype demonstrating the mechanics behind a
command-and-control check-in loop: an agent that polls on a schedule, a server
that queues tasks and reads responses, and a shared cryptographic helper that
wraps payloads with AES-256-GCM.

It is intentionally small so you can read every file end to end instead of
digging through a framework:

- **Shared cryptography (`common/crypto.go`)** - isolates encryption and decryption
  so the agent and server agree on packet format.
- **Listener (`server/main.go`)** - accepts beacon check-ins, manages queued
  work, and decrypts incoming payloads.
- **Agent (`agent/main.go`)** - performs periodic check-ins with jitter, fetches
  encrypted tasks, and returns results.

## Component breakdown

| Path | Role | What to verify before running |
|---|---|---|
| `common/crypto.go` | AES-256-GCM helpers | Key sourcing, nonce generation/uniqueness, error handling |
| `server/main.go` | Listener & task queue | Bind address, TLS/listener setup, auth/allowlisting |
| `agent/main.go` | Beacon client | Target URL, sleep/jitter bounds, custom headers |
| `assets/logo.png` | Repository branding | Embedded in README header |

## Install

```bash
git clone https://github.com/ikpehlivan/Go-C2-Beacon
cd Go-C2-Beacon
go mod init Go-C2-Beacon
```

## Usage

Run the listener first, then start the agent in a separate shell inside your
lab network:

```bash
# Terminal 1 - listener
go run server/main.go

# Terminal 2 - beacon agent
go run agent/main.go
```

For repeatable builds during lab testing:

```bash
go build -o bin/server ./server/main.go
go build -o bin/agent ./agent/main.go
```

## Design notes & limitations

- **Transport & OPSEC:** Custom HTTP headers and jitter reduce fixed-interval
  beaconing in basic captures, but they do not replace proper TLS certificate
  validation or realistic EDR/NDR telemetry testing.
- **Cryptography:** AES-256-GCM provides confidentiality and integrity, not key
  management. Do not ship hardcoded or repository-committed keys outside an
  isolated testbed.
- **Scope:** This is a prototype rather than a full operator platform (no
  multi-user teamserver, transport rotation, or production persistence suite).

## Project layout

```text
Go-C2-Beacon/
├── agent/
│   └── main.go
├── assets/
│   └── logo.png
├── common/
│   └── crypto.go
├── server/
│   └── main.go
└── README.md
```

## Disclaimer

For **authorized** security testing, lab exercises, and education only. Use it
only against infrastructure you own or have explicit written permission to
assess. The author takes no responsibility for misuse.

## License

MIT - see [LICENSE](LICENSE).
