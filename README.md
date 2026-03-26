# Doorbell Unlock — Hands-Free Smart Lock with Face Recognition + 2FA

> When your hands are full of groceries, dogs, or packages — your front door should just open.

A contextual smart lock system that uses an existing doorbell camera for face recognition and situational awareness, with a rotating QR code pushed to a smartwatch as 2FA.

## Concept

Traditional smart locks require you to fumble with an app, enter a code, or fish out keys — exactly when your hands are least available. This system detects **who you are** and **that you need help**, then unlocks hands-free with proper 2FA security.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                        DETECTION PHASE                          │
│                                                                 │
│  Doorbell Camera ──→ Face Recognition ──→ Identity Confirmed    │
│        │                                                        │
│        └──────────→ Context Detection ──→ Hands Full / Dogs     │
│                     (groceries, packages,   Detected             │
│                      multiple dogs, etc.)                       │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                    Both conditions met
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                          2FA PHASE                              │
│                                                                 │
│  Server generates one-time token ──→ QR code pushed to watch    │
│                                                                 │
│  User raises wrist to doorbell camera (no tapping needed)       │
│                                                                 │
│  Camera reads QR code ──→ Token validated ──→ Door unlocks      │
└─────────────────────────────────────────────────────────────────┘
```

## Security Model

This is a **two-factor authentication** system:

| Factor | What | How |
|--------|------|-----|
| **1. Biometric** | Face recognition | Doorbell camera matches against enrolled faces |
| **2. Possession** | One-time QR code | Rotating token pushed to paired smartwatch only |

### Security Properties

- **Face alone won't unlock** — requires the QR code from the watch
- **QR code alone won't unlock** — requires face match first
- **QR codes are one-time use** — TOTP-based, expire in 30 seconds
- **QR codes are device-bound** — pushed only to a specific paired watch via FCM
- **Context-gated** — only triggers when hands-full condition is detected (configurable)
- **All processing is local** — face recognition runs on your own server, no cloud dependency for the critical path
- **Replay-resistant** — each QR encodes a unique nonce + timestamp

### Threat Model

| Threat | Mitigation |
|--------|------------|
| Photo of your face | Requires simultaneous possession of watch QR |
| Stolen/cloned watch | Requires face match + context detection |
| Shoulder-surfed QR | Codes expire in 30 seconds, one-time use |
| Network interception | Lock commands over local network only (no cloud relay) |
| Compromised server | Face embeddings stored as vectors (not photos), lock API requires auth token |
| Camera feed hijacking | go2rtc stream is local-only, not exposed to internet |
| Adversarial attack on face recognition | Context requirement (hands full) adds a second visual gate |

### Open Questions for Security Review

- [ ] Should there be a cooldown period after failed face matches?
- [ ] Should the system require both face AND context, or allow face-only with explicit watch tap?
- [ ] Is TOTP (time-based) or HOTP (counter-based) better for the QR tokens?
- [ ] Should face embeddings be encrypted at rest?
- [ ] What's the acceptable false-positive rate for face recognition in this context?
- [ ] Should there be a geofence requirement (phone GPS near home) as a third factor?
- [ ] Rate limiting on unlock attempts?
- [ ] Audit log requirements — what should be logged and for how long?
- [ ] Should the system degrade gracefully (e.g., fall back to PIN) if face recognition fails?
- [ ] Physical security: can someone defeat the system by covering/obscuring the camera?

## Architecture

```
┌──────────────┐     ┌───────────────┐     ┌──────────────────┐
│  Doorbell    │     │  Home Server   │     │  Pixel Watch 3   │
│  Camera      │────→│  (Ubuntu)      │────→│  (Wear OS 5)     │
│  (Nest/etc)  │     │                │     │                  │
│              │◄────│  - go2rtc      │     │  - FCM receiver  │
│              │     │  - Face recog  │     │  - QR display    │
│  Reads QR ───│────→│  - QR decoder  │     │  - Status tile   │
│  from watch  │     │  - Lock API    │     │                  │
└──────────────┘     │  - Token gen   │     └──────────────────┘
                     │                │
                     │       │        │
                     └───────┼────────┘
                             │
                     ┌───────▼────────┐
                     │  Smart Lock    │
                     │  (WiFi/Z-Wave) │
                     │                │
                     │  Lock/Unlock   │
                     │  via local API │
                     └────────────────┘
```

## Components

### Server-Side (Python)
- **Face Recognition Engine** — Enrolls faces from reference photos, matches against doorbell frames in real-time
- **Context Detector** — Analyzes doorbell frames for hands-full conditions (packages, dogs, groceries)
- **Token Generator** — Creates TOTP-based one-time tokens, encodes as QR
- **QR Reader** — Decodes QR codes from doorbell camera frames when watch is raised
- **Lock Controller** — Sends lock/unlock commands to smart lock via local API
- **Event Logger** — Audit trail of all detection events, unlock attempts, and outcomes

### Watch App (Wear OS / Kotlin)
- **FCM Receiver** — Receives push notifications with QR token
- **QR Display** — Full-screen QR code display, auto-expires after 30 seconds
- **Status Tile** — Shows lock status (locked/unlocked/pending)
- **Manual Override** — Tap-to-unlock with PIN as fallback

### Camera Integration
- Uses existing doorbell camera stream via go2rtc (RTSP)
- No additional hardware required
- Supports any camera that can provide an RTSP/RTSPX stream

### Lock Integration
- **WiFi locks** — Direct HTTP/local API commands
- **Z-Wave locks** — Via Z-Wave JS UI websocket API
- **Matter locks** — Future support
- Abstracted lock interface — add new lock types easily

## Hardware Requirements

- Doorbell camera with RTSP/video stream access
- Smart lock with local API or Z-Wave
- Wear OS smartwatch (Pixel Watch, Galaxy Watch, etc.)
- Always-on home server (Ubuntu, Raspberry Pi 4+, etc.)
- Z-Wave USB stick (if using Z-Wave lock)

## Privacy

- **All face processing is local** — no cloud face recognition APIs
- **Face data stored as mathematical embeddings** — not photos
- **Camera frames are processed and discarded** — not stored
- **No internet required** for the unlock flow (except initial FCM push)
- **Audit logs** stored locally with configurable retention

## Status

🚧 **In Development** — Architecture and security review phase

### Roadmap

- [x] Concept and architecture design
- [x] Security model and threat analysis
- [ ] Lock integration research (WiFi + Z-Wave)
- [ ] Face recognition pipeline (local, real-time)
- [ ] Context detection model (hands full, dogs, packages)
- [ ] QR token generation and validation
- [ ] Wear OS app (FCM + QR display)
- [ ] QR reading from doorbell camera
- [ ] End-to-end integration testing
- [ ] Security audit and hardening
- [ ] Fallback modes (PIN, manual unlock)

## Contributing

This project is in early design phase. Security feedback and suggestions are especially welcome — please open an issue or PR.

## License

MIT
