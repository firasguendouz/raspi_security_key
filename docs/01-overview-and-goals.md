# Overview and Goals

## Vision

A **physical key** you plug into your machine to verify login: the device holds secrets and signs or responds to challenges only after you are present (PIN + button). It is **not** tamper-proof, **not** certified, and **not** enterprise-grade. It is a **personal cryptographic authenticator** for your own machines.

## Strict Definition: "Personal Authenticator"

- **Single primary user** — you.
- **Small number of trusted hosts** — only machines you enroll.
- **Offline-first** — no cloud or network required for core auth.
- **Physical presence required** — PIN and button (and optionally hostname on display).
- **If stolen** — security depends on your mitigations (PIN, timeout, encrypted storage, host enrollment). No claim of hardware tamper resistance.

This scope is valid for: SSH unlock, local login gating, decrypting local secrets, signing internal requests, and protecting dev machines.

## Use Cases (Order of Focus)

1. **Web authentication (v1 focus)** — Gmail, GitHub, and similar; browser or host client talks to the key over USB; protocol is designed for this first.
2. **Later:** Linux login (PAM), SSH key signing, signing arbitrary internal commands (API calls, deployments, trades).

## Principles

- **Web auth first** — protocol and docs are designed for web authentication; then extensible to PAM, SSH, and internal signing.
- **Extension points** — document how to add multi-account, backup key, or other enhancements without changing core assumptions.

## Strategic Value: Hardware Root Key

Position this device as your **Hardware Root Key** for:

- **SSH access** — unlock or sign SSH operations from enrolled hosts.
- **Deploy scripts** — gate production deployments with physical approval.
- **AI agent production actions** — confirm sensitive or production actions from agents.

This aligns with an ecosystem mindset: one physical root of trust you plug in where you need confirmation. Build it once with clear boundaries; plug it wherever you need physical confirmation.
