# Security Model

## Assumptions

1. You control **physical access** to the device most of the time.
2. An attacker **may steal** the device.
3. The **SD card can be imaged** (cloned).
4. The **host may be compromised** (malware, stolen laptop).
5. There is **no hardware secure element** — no tamper-resistant chip; security is from software and operational discipline.

## No WLAN

**No WLAN reduces remote attack surface.** The device has no wireless stack; an attacker cannot talk to it over the network. **Physical attacks remain:** theft, cloning the SD card, or using a compromised host. Mitigations (encryption, PIN, button, host enrollment) address those.

## Minimum Security Baseline

You must implement all of the following:

1. **Encrypted key storage** — key material in an encrypted partition (or equivalent); **PIN required** to unlock; **no plaintext keys at boot**. If the SD card is cloned, the attacker still needs the PIN.
2. **Physical confirmation** — **mandatory button** for signing or unlock. No silent approval.
3. **Session lock** — auto-lock after a timeout; **unplug = immediate lock**.
4. **Limited host enrollment** — only **enrolled hosts** can send challenges. Host Enrollment Mode: physical action to add a host; store host public key (or identifier) on the device. Do not allow arbitrary hosts.

## Security Guarantees (v1)

What we aim to guarantee in v1:

- No use of the key **without PIN** (when locked).
- No **silent signing** — button required for each approval.
- Only **enrolled hosts** can request authentication.

## Security Non-Guarantees (v1)

We do **not** guarantee:

- **Tamper resistance** — the device can be opened and the SD card cloned or modified.
- **FIDO2 or similar certification** — this is not a certified hardware security key.
- **Hardware-security-key grade** — no secure element, no formal certification.
- **Both host and device stolen** — that scenario is out of scope; assume catastrophic and mitigate by revocation and key rotation where possible.

## Attack Scenarios and Outcomes

- **Stolen device:** Attacker cannot use it without PIN. Cannot clone useful secrets without PIN (encrypted store). Cannot get a signature without the button. Document this explicitly.
- **Cloned SD:** Encrypted store protects secrets; PIN still required to unlock.
- **Compromised host:** Button prevents silent signing; session timeout limits how long a stolen session can be abused.
- **Both host and device stolen:** Treat as catastrophic; out of scope for v1 guarantees. Revocation and rotation are operational responses.

Be **explicit** in docs and UX so users understand what is and is not protected.

## What We Do NOT Do

- Do **not** claim FIDO2 (or U2F) compatibility in v1.
- Do **not** use the phrase "hardware security key" in a way that implies certification or tamper resistance.
- Do **not** allow **auto-sign** without a button press.
- Do **not** store **private keys unencrypted** on disk.
