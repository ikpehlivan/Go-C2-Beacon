<p align="center">
  <img src="assets/logo.png" width="380" alt="Go-C2-Beacon Logo">
</p>

# Go-C2-Beacon

A minimal HTTP/S beacon and listener prototype in Go for studying periodic check-ins, jitter, and AES-256-GCM packet encryption in isolated lab environments.

## Repository Layout

- `common/crypto.go` - AES-256-GCM encryption and decryption helpers
- `server/main.go` - Listener managing queued tasks and decrypting incoming beacon payloads
- `agent/main.go` - Client checking in on a schedule, pulling encrypted work, and returning output
- `assets/logo.png` - Repository logo

## Details

- **Transport & OPSEC:** Uses custom HTTP headers and jittered intervals to avoid fixed check-in cadences; not a substitute for TLS verification or production EDR/NDR testing.
- **Cryptography:** Wraps payloads with AES-256-GCM for confidentiality and integrity. Review key and nonce handling before running outside a local testbed.

## Prerequisites

- Go 1.20+
- An isolated lab or test network

## Setup & Usage

```bash
git clone [https://github.com/ikpehlivan/Go-C2-Beacon](https://github.com/ikpehlivan/Go-C2-Beacon)
cd Go-C2-Beacon
go mod init Go-C2-Beacon

# Server
go run server/main.go

# Agent
go run agent/main.go
```
# Scope & Disclaimer
For education, lab work, and authorized assessments with written permission only. Do not use against systems you are not authorized to test.

* İlteriş Kaan Pehlivan - Offensive Security Researcher/Penetration Tester
