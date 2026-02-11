# Architecture

## High-Level: No WLAN

**Host PC ↔ USB ↔ Pi Zero v1.3**

The device has **no network interfaces**. All authentication is over USB; offline-only by design.

## Device Responsibilities

- **Identify** as a USB gadget (HID preferred; CDC allowed in dev).
- **Receive** auth request (challenge) from the host.
- **Require physical presence** — button press to approve; no silent signing.
- **Unlock secrets** only after PIN (and optional display of context, e.g. hostname).
- **Produce response** — signature or HMAC over the challenge.
- **Lock** on unplug or after a timeout.

## Host Responsibilities

- **Detect** the device (e.g. as HID or serial).
- **Send** challenge (and optionally hostname or context for display).
- **Verify** response (signature or HMAC).
- **Gate** login, SSH, or whatever integration you choose (PAM, custom login, browser bridge for web auth).

## Trust Model

- **Single primary user** — the owner of the key.
- **Only enrolled hosts** can request auth: Host Enrollment Mode, with physical action and storage of host public key on the device. Arbitrary hosts are not allowed.

## Data Flow

1. User plugs the key into the host.
2. Host detects the device.
3. Host sends an auth request (challenge; optionally hostname).
4. Device may show context (e.g. hostname) and **requires user to press the button**.
5. Key responds with signature or HMAC.
6. Host verifies and grants or denies login (or other action).

**No auto-sign without button** — malware cannot trigger a signature silently.

## Architecture Diagram

```mermaid
flowchart LR
  subgraph host [Host PC]
    Client[Client / Daemon]
    Login[Login / Auth Gate]
    Client --> Login
  end
  subgraph usb [USB]
    Link[USB Link]
  end
  subgraph device [Pi Zero v1.3]
    Gadget[USB HID Gadget]
    AuthService[Auth Service]
    PINButton[PIN and Button]
    Storage[Encrypted Storage]
    Gadget --> AuthService
    AuthService --> PINButton
    AuthService --> Storage
  end
  host --> Link
  Link --> device
```

Core auth does not depend on any cloud or network service; optional backup or sync can be designed later without changing this architecture.
