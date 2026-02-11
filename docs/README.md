# Personal Cryptographic Authenticator — Documentation

A **personal cryptographic authenticator** for your own machines: a USB key built on Raspberry Pi Zero v1.3 (no WLAN) that verifies your login via challenge–response over USB HID. This project is documented as specs and structure only (no code here). Primary use case for v1 is **web authentication** (e.g. Gmail, GitHub); design is extensible to Linux login (PAM), SSH key signing, and signing internal commands.

**Do not** call this a "hardware security key" in formal contexts; use **"personal authenticator"**. It is not tamper-proof, not certified, and not enterprise-grade.

---

## Prerequisites

- **Raspberry Pi Zero v1.3** (no WLAN)
- USB cable (data-capable, for gadget mode)
- Host OS: Windows, Linux, or macOS

---

## Documentation Map

| Document | Description |
|----------|-------------|
| [01-overview-and-goals.md](01-overview-and-goals.md) | Vision, strict definition of "personal authenticator", use cases, principles |
| [02-hardware.md](02-hardware.md) | Pi Zero v1.3, USB gadget (HID / CDC), button + LED, power |
| [03-architecture.md](03-architecture.md) | Host ↔ USB ↔ device; device and host responsibilities; data flow |
| [04-protocols-and-auth.md](04-protocols-and-auth.md) | Auth flow, crypto roles, session lock, Host Enrollment Mode |
| [05-fullstack-tech.md](05-fullstack-tech.md) | Device stack, host stack, communication, style choices |
| [06-ux-and-design.md](06-ux-and-design.md) | User flows, feedback (LED / host), physical design |
| [07-security-model.md](07-security-model.md) | Assumptions, baseline, guarantees, non-guarantees, attack scenarios |
| [08-roadmap.md](08-roadmap.md) | Phases: USB + PIN + button → host enrollment → web auth → PAM / SSH / beyond |
| [09-operational-guidelines.md](09-operational-guidelines.md) | Storage, key rotation, if lost, revoking hosts |

Read [01-overview-and-goals.md](01-overview-and-goals.md) first for context and scope.
