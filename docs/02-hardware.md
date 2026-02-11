# Hardware

## Hardware Inventory (What You Have)

From your setup (top to bottom):

- **16×2 LCD display** (HD44780 type)
- **Raspberry Pi Zero** — confirm model: photo may suggest **Zero 2 W** (Mini HDMI, 2× micro USB, microSD, 40-pin GPIO). The plan assumes **v1.3 (no WLAN)**; if it is Zero 2 W: more powerful, has Wi‑Fi (disable for same security story), faster crypto. **Either works;** document "confirm model" and that both are valid.
- **USB-to-TTL serial adapter** (CH340 / CP2102 style)
- **microSD card** (32GB)
- **Li-Po battery** with charging/protection board

This is a **solid hardware base.**

## Raspberry Pi Zero (Confirm Model)

This project can use **Raspberry Pi Zero v1.3** (no WLAN) or **Zero 2 W** (Wi‑Fi can be disabled):

- **v1.3:** USB OTG, **no Wi‑Fi**, smaller attack surface, no WLAN stack.
- **Zero 2 W (if that’s what you have):** more powerful, Wi‑Fi (disable in use), faster crypto. Same authenticator story if Wi‑Fi is off.

Relevant specs for either:

- **USB OTG** — device (gadget) mode is the core of the design.
- **GPIO** — for button, LED, and optionally the LCD (see below).
- **Power** — from host USB or external 5 V supply; observe current limits for the host port.

## USB Mode

- **USB HID gadget (recommended)** — the device presents itself as a HID device; no custom host drivers, behaves like a real security token. Document and implement HID as the **target** for production.
- **CDC (serial) as dev mode** — allowed for the fastest first prototype; then move to HID. Document HID as target and CDC as dev-only.

Rationale: HID looks like a proper security token to the OS and avoids exposing a generic serial debug channel in production.

## Component Review

### LCD 16×2 (HD44780)

- **Good for:** device status, PIN entry feedback, "Approved / Denied", host name during enrollment, remaining unlock time.
- **Security upgrade over LED-only:** e.g. show `Host: firas-laptop` / `Press button to approve` so the user approves with context; prevents blind approval and silent signing. **Much safer than LED-only.**
- **Electrical:** Many 16×2 units are **5 V logic**; Pi GPIO is **3.3 V**. Check if your LCD is 5 V tolerant, or **use an I2C backpack** (recommended — cleaner than parallel 16-pin). **Recommend I2C backpack module for the LCD.**

### Raspberry Pi Zero

- Confirm whether you have v1.3 (no WLAN) or Zero 2 W (disable Wi‑Fi for the same story). Document "confirm model" in your build notes; both are valid.

### USB–TTL Adapter

- **Keep it.** Use for: first boot setup, debugging, **recovery if the USB gadget breaks**. Prevents soft-brick. Document in operational guidelines (e.g. how to recover via serial).

### Li-Po Battery

- For a **USB authenticator v1:** you **do not need** a battery. Host USB = simpler, safer, less attack surface. Battery adds charging logic, power management, and more failure points. Use battery only if you want pocket-portable. **For v1: USB-powered only.** Document this in the roadmap and here.

## How to Use What You Have for v1

For the v1 personal authenticator, use:

- **Pi Zero** (v1.3 or Zero 2 W with Wi‑Fi disabled)
- **LCD** — add in Phase 3, after the core works (see roadmap)
- **1× button** (required)
- **USB cable** (data port)
- **No battery** — USB-powered only

**Optional:** 1× status LED.

## Physical Layout

Document a layout like:

```
[ LCD ]
[ Pi Zero ]
[ Button ]
```

USB cable comes out like a real hardware token.

## Button and LED (Recommended v1 Hardware)

**Strongly recommended** for a usable authenticator:

- **1× button** — confirm each signing or unlock; no approval without physical press.
- **1× LED** — indicate ready / waiting for PIN / processing / error.

These differentiate a "toy" from a **usable authenticator**. Wire the button and LED to GPIO; power and data come from the USB cable (data-capable port).

## Electrical Notes (LCD)

- LCD 16×2 often uses **5 V logic**; Pi GPIO is **3.3 V**.
- **Check 5 V tolerance** of your LCD, or use an **I2C backpack** (recommended; parallel 16-pin is messier).
- **Recommend I2C backpack module for the LCD.**

## Optional Later

- Enclosure for physical protection and portability.
- Battery only if you need pocket-portable use; for v1, **USB-powered only** is simpler and reduces attack surface (no charging or power-management logic).

## Power

- **Host USB** — preferred for v1: one cable for data and power. **v1: USB-powered only; no battery.**
- **External supply** — if the host cannot supply enough current; note micro-USB current limits.

No network interfaces are required; the device is offline-only by design.
