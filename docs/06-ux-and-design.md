# UX and Design

## User Flow

1. User **plugs** the key into the host.
2. If the device is **locked**, user **enters PIN** (on device or host, depending on implementation).
3. For each signing or unlock request, user **must press the button** on the device.
4. Host shows **result** (login granted, SSH allowed, etc.).

**Without a button press, no approval.** This prevents malware from triggering signatures silently. Do not treat button as optional for v1.

## Feedback

- **On device:** LED states (e.g. ready / waiting for PIN / processing / error). Optional: small display (e.g. 16×2) for hostname and "Approve?" for stronger context.
- **On host:** notification or login screen message — clear success or failure.

Design for **single-hand use** and **clear success/failure** states so the user never doubts whether the key approved.

## Security Upgrade: Flow with LCD (vs LED-only)

Instead of blind approval, use the LCD to show **context** before the user presses the button:

1. **Host** sends challenge **and hostname** (or operation type).
2. **LCD** shows e.g. `SSH from: firas-desktop` / `Approve?` (or `Host: firas-laptop` / `Press button to approve`).
3. **User** presses button only if the request is expected.
4. **Signature** is sent.

This prevents malware from signing silently (user sees *who* is asking) and is **much stronger than LED-only**. Document in protocol and architecture: host sends hostname with the challenge; device displays it before requiring the button press.

## Physical Design

- **Cable-attached key** — USB cable out like a real hardware token.
- **Button and LED** are part of the minimum usable design; optional display improves safety by showing *who* is requesting (e.g. hostname).
- Size and placement: keep the device and cable manageable on a desk or in a bag.

## Accessibility

- Single-hand operation where possible.
- Clear, unambiguous states (e.g. LED patterns or short messages) so success and failure are obvious.

## Future

- Small screen for hostname and approval text.
- Backup key or multi-account flows (document as extensions, not required for v1).
