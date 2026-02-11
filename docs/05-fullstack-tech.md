# Full-Stack Technology

## Device Stack (Pi Zero v1.3)

- **OS:** Raspberry Pi OS (Lite) or similar minimal image.
- **USB:** **HID gadget** as target; **CDC (serial)** allowed as dev mode for faster prototyping.
- **Auth service:** logic that receives challenges, checks PIN, waits for button, accesses secrets, produces response.
- **Encrypted key store:** secrets in an encrypted partition or equivalent; **no plaintext keys at boot**.
- **PIN verification** and **button + LED** (and optionally LCD) for user interaction.

**No network interfaces required; offline-only by design.** No Wi‑Fi or other network stack on the device.

## Host Stack

- **OS:** Windows, Linux, or macOS.
- **USB:** generic HID client (no custom driver when using HID); or serial client in CDC dev mode.
- **Client daemon or app:** sends challenges, receives responses, verifies signature or HMAC.
- **Integration:** browser extension or bridge for web auth (v1); later PAM, custom login, SSH agent, or script hooks.

## Communication

- **Over USB:** HID or CDC; message format is request/response (challenge from host, signature or HMAC from device). Exact framing is an implementation detail.

## Style

- **Minimal dependencies** — as few moving parts as possible on device and host.
- **Security-first** — no auto-sign without button; no network on device; no plaintext keys.
- **Incremental build** — get USB + challenge-response working first, then add PIN, button, enrollment, and UI.
