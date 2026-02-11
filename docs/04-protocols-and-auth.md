# Protocols and Authentication

## Auth Flow (Conceptual)

- The **host** sends a **challenge** (and optionally context such as hostname or operation type).
- The **key** responds only after PIN (if locked) and **button press**, with a **signature** or **HMAC** over the challenge.
- No passwords or raw secrets are sent over the wire.

**Web auth first:** the protocol is designed so the browser or host client can talk to the key for services like Gmail or GitHub; the same flow extends to PAM, SSH, or internal signing.

## Crypto Roles

- **Key (device):** holds the secret(s); never exports them. Uses them only to sign or HMAC challenges after user confirmation.
- **Host:** holds only public material or challenges; verifies signatures or HMACs.

Algorithms (to be chosen at implementation time): e.g. **Ed25519** for signatures, **HMAC-SHA256** for symmetric binding. Names only here — no code.

**No plaintext keys on disk.** Key material lives in an **encrypted partition** (or equivalent); unlocked only after PIN entry. Cloning the SD card does not reveal secrets without the PIN.

## Session Lock

- **Unplug** — immediate lock.
- **Auto-lock** after a configured time (e.g. X seconds).
- Optional **inactivity timeout**.

Re-plug or re-enter PIN to unlock again.

## Host Enrollment Mode

- **Physical action** required to enroll a new host (e.g. special button sequence or menu).
- Host’s **public key** (or equivalent identifier) is stored on the device.
- **Only enrolled hosts** can send challenges that the device will respond to.

Do **not** allow arbitrary hosts; document the enrollment flow clearly so that "only your machines can talk to it" is enforced.

## What We Do Not Claim (v1)

- **FIDO2 / U2F compatibility** — not claimed in v1; can be referenced as a future direction only.
