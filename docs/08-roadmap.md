# Roadmap

**Do not start with everything at once.** Mixing USB gadget + crypto + GPIO + LCD driver + PIN + encryption in one go is a debugging nightmare. **Build minimal core first**, then add components incrementally.

## Recommended Build Order

### Phase 1: Minimal Core (No LCD Yet)

- Flash OS.
- Setup USB gadget (HID or CDC for dev).
- Basic challenge-response over USB.
- **No LCD yet** — get the link and crypto working first.

Optionally add PIN and timeout in this phase so the device can lock/unlock; add the button in Phase 2 if you prefer to validate USB + challenge-response first.

### Phase 2: Button + Physical Confirmation

- Add **button**.
- Enforce **physical confirmation** — button required to approve each operation (signing, unlock).
- **PIN** required to unlock the session (if not already in Phase 1).
- **Timeout and unplug** lock the device.

Get the minimal loop: plug in, unlock with PIN, respond to a challenge only after button press, lock on unplug or timeout.

### Phase 3: LCD + Host/Status

- Add **LCD** (16×2 with I2C backpack recommended).
- Display **host + status** — hostname, "Approve?", remaining unlock time, Approved/Denied.

This gives you the security upgrade of context before approval (see UX and Design).

### Phase 4: Host Enrollment + Better UX

- **Host enrollment:** only enrolled hosts can talk to the device; physical action to add a host; store host identity on device.
- Improve **host UI** and **session timeouts**; clear feedback and error handling.

### Phase 5: Extend Use Cases

- **Web auth** — Gmail, GitHub, etc.; browser or host bridge talks to key.
- **Linux login (PAM)** — gate login with the key.
- **SSH key signing** — use the key to sign SSH operations.
- **Signing internal commands** — API calls, deployments, trades; document the pattern.

### Phase 6: Optional Enhancements

- **FIDO2 / U2F** — only if you choose to pursue; do not claim compatibility until implemented and verified.
- Multi-account, backup key, NFC, battery, case — all optional and documented as extensions.

**Principle:** Build minimal core first; don’t mix all components at once.
