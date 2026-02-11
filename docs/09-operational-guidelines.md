# Operational Guidelines

Operational mistakes can undermine security faster than crypto flaws. Document and follow these practices.

## How to Store the Device

- When **not in use**, keep it in a controlled place (e.g. locked drawer or bag).
- Avoid leaving it **plugged in and unattended** — unplug when you leave the machine.
- Treat it like a physical key: loss or theft has implications (see below).

## When to Rotate Keys

- Define a **recommended cadence** (e.g. yearly or after any suspicion of compromise).
- Document **how to revoke and re-enroll**: generate new keys, update enrolled hosts, re-enroll each host with the new device identity.

## What to Do If Lost

- **Revoke** the device on all hosts that had it enrolled (remove from allowed list, invalidate sessions).
- **Rotate secrets** where possible (e.g. SSH keys, service credentials that were gated by this key).
- Document a **recovery flow**: how you regain access to systems that required the key (e.g. backup codes, recovery keys, or manual re-enrollment of a new key).

## How to Revoke a Host

- **Remove** the host from the enrolled list on the device (via the documented enrollment/settings flow).
- After revocation, that host can no longer request authentication from the key.
- Document the **procedure** so you can revoke a lost or compromised machine quickly.

## Recovery via USB–TTL (Serial)

- **Keep** the USB-to-TTL serial adapter (CH340 / CP2102 style). Use it for first boot setup, debugging, and **recovery if the USB gadget breaks** (e.g. bad config that prevents the device from enumerating). Serial console access prevents soft-brick. Document the steps to connect and recover (e.g. which GPIO pins, baud rate, how to re-enable or fix the gadget config).

## Rationale

These guidelines exist so that:

- The key is not left in a state where an attacker can use it (e.g. plugged in unattended).
- Compromise or loss leads to clear actions (revoke, rotate, recover) rather than uncertainty.
- Revocation of a host or key is straightforward and repeatable.

Make the procedures **explicit and actionable** in your runbooks or admin docs.
