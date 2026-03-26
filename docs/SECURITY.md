# Security Design Document

## Overview

This document details the security architecture of the Doorbell Unlock system for peer review. The system combines biometric authentication (face recognition) with a possession-based second factor (one-time QR code on a smartwatch) to enable hands-free door unlocking.

## Authentication Flow

```
Time ──────────────────────────────────────────────────────────────→

t=0     Camera detects motion / person approaching
t=1s    Face recognition starts (continuous frame analysis)
t=2-3s  Face matched against enrolled embeddings (threshold: configurable)
t=3s    Context detection: are hands occupied? (parallel with face recog)
t=3s    IF face_match AND context_trigger:
t=3.1s      Generate TOTP token (30s window)
t=3.2s      Encode as QR code
t=3.3s      Push via FCM to paired watch
t=4-5s  Watch displays QR code
t=5-10s User raises wrist to camera
t=10s   Camera decodes QR from video frame
t=10.1s Validate token: correct value + not expired + not replayed
t=10.2s Send unlock command to lock
t=10.5s Door unlocks
t=40s   Auto-relock (configurable timer)
```

## Token Design

### Option A: TOTP (Time-Based One-Time Password)
- Standard RFC 6238
- 30-second windows
- Shared secret between server and watch app
- Pro: Well-understood, standard algorithm
- Con: Requires time sync between server and watch

### Option B: Challenge-Response
- Server generates random challenge per unlock attempt
- Challenge encoded in QR, signed with device-specific key
- Server validates signature
- Pro: No time sync needed, each token is unique to the attempt
- Con: More complex implementation

### Option C: Hybrid (Recommended)
- Server generates a nonce + timestamp + HMAC
- QR encodes: `{nonce}:{timestamp}:{hmac(nonce + timestamp, shared_secret)}`
- Validation: HMAC matches, timestamp within 30s window, nonce not in replay cache
- Pro: Time-bounded, replay-resistant, doesn't require precise time sync
- Con: Slightly more complex than pure TOTP

## Face Recognition

### Enrollment
- Multiple reference photos from different angles and lighting
- Photos processed to 128-dimensional face embeddings (dlib/InsightFace)
- Only embeddings stored — original photos can be deleted after enrollment
- Embeddings encrypted at rest (AES-256)

### Matching
- Euclidean distance between live frame embedding and enrolled embeddings
- Configurable threshold (default: 0.6 — lower = stricter)
- Requires N consecutive frame matches to confirm (default: 3 frames)
- Anti-spoofing: liveness detection (blink, head movement) — optional, adds latency

### False Positive / Negative Rates
- At threshold 0.6: ~0.1% false positive rate (1 in 1000 strangers match)
- Combined with QR 2FA: effective false positive rate ≈ 0 (need BOTH factors)
- False negative rate at 0.6: ~5% (1 in 20 legitimate attempts fail → fall back to PIN)

## Context Detection

### Purpose
Context detection adds a **situational gate** — the system only activates when it determines you actually need hands-free entry. This:
1. Reduces the attack surface (can't trigger with just a face photo)
2. Prevents accidental unlocks (walking past the door)
3. Makes the system useful only when needed

### Detection Categories
- **Dogs on leash** — detect dog(s) + leash lines
- **Carrying packages** — large objects occluding torso/arms
- **Grocery bags** — bags in both hands
- **Stroller/cart** — wheeled objects
- **Arms full** — pose estimation showing arms occupied

### Implementation Options
1. **YOLO v8/v9** — local object detection, fast, can detect dogs/packages/bags
2. **Claude Vision API** — send frame, ask contextual question, higher accuracy but adds latency + cloud dependency
3. **Hybrid** — YOLO for fast dog/package detection, Claude for ambiguous cases

### Configurable Modes
- `REQUIRE_CONTEXT` — only activates when hands-full detected (default)
- `FACE_ONLY` — face match triggers QR push regardless (less secure, more convenient)
- `ALWAYS_QR` — skip face recognition, just push QR on motion (least secure)

## Lock Command Security

### Local Network Only
- Lock commands never traverse the internet
- Server → Lock communication is on the LAN only
- No cloud relay, no port forwarding

### API Authentication
- Lock control endpoints require a bearer token
- Token is generated at server startup, stored in memory only
- Watch app receives token during initial pairing

### Command Signing
- Each unlock command includes: `{lock_id}:{timestamp}:{nonce}:{hmac}`
- Lock controller validates HMAC before executing
- Prevents replay of captured unlock commands

## Data Storage

| Data | Storage | Encryption | Retention |
|------|---------|------------|-----------|
| Face embeddings | Server disk | AES-256 at rest | Until manually deleted |
| Reference photos | Not stored | N/A | Deleted after enrollment |
| Camera frames | Memory only | N/A | Discarded after processing |
| TOTP shared secret | Server + Watch | Keystore / encrypted file | Permanent |
| Audit logs | Server disk | Plaintext (no PII) | 90 days (configurable) |
| QR tokens | Memory only | N/A | Discarded after validation |
| Replay cache (nonces) | Memory | N/A | 5 minutes TTL |

## Audit Logging

Every event is logged with timestamp:
- Motion detected
- Face recognition attempt (match/no match, confidence score)
- Context detection result
- QR code pushed (to which device)
- QR code scanned (valid/invalid/expired/replayed)
- Unlock command sent
- Lock state change confirmed
- Failed attempts (face mismatch, expired QR, replay attempt)

Logs do NOT contain:
- Camera frame data
- Face embedding vectors
- QR token values (only hash)
- Lock API credentials

## Attack Scenarios

### 1. Printed Photo Attack
- **Attack**: Hold a photo of the enrolled user's face to the camera
- **Mitigations**:
  - Context detection (photo holder's hands are occupied holding the photo, but no dogs/packages)
  - Optional liveness detection (blink/movement)
  - QR 2FA still required (attacker doesn't have the watch)
- **Risk**: Low — requires both photo AND stolen watch

### 2. Stolen Watch
- **Attack**: Steal the smartwatch and approach the door
- **Mitigations**:
  - Face recognition will fail (wrong person)
  - Watch lock screen / wrist detection
  - Remote wipe via Google Find My Device
- **Risk**: Low — requires both watch AND matching face

### 3. Relay Attack
- **Attack**: Relay the doorbell video to a remote accomplice who has the watch
- **Mitigations**:
  - QR must be physically present in the camera's field of view
  - Token has 30-second expiry
  - Face must also be in the same frame / recent frames
- **Risk**: Medium — sophisticated but theoretically possible

### 4. Server Compromise
- **Attack**: Gain access to the home server
- **Mitigations**:
  - Face embeddings encrypted at rest
  - Lock API token in memory only
  - Server hardening (firewall, SSH keys, fail2ban)
  - Lock has its own physical security (can't be unlocked without valid Z-Wave/WiFi command)
- **Risk**: High impact if successful — standard server security applies

### 5. Camera Obscured/Blocked
- **Attack**: Cover the camera to prevent face recognition, then pick the lock
- **Mitigations**:
  - Camera obstruction detection (sudden black/covered frame)
  - Alert notification on obstruction
  - Physical lock still requires key/code
  - This is a physical attack — digital security can only alert, not prevent
- **Risk**: N/A — outside the digital threat model

## Recommendations for Reviewers

Please consider:
1. Is the token design (Option C) sound, or should we use a different approach?
2. Are there attack vectors we haven't considered?
3. Is the face recognition threshold appropriate for a door lock?
4. Should context detection be mandatory or optional?
5. What additional logging/alerting would you recommend?
6. How should we handle the "degraded mode" (camera failure, network issues)?
7. Should there be a physical kill switch to disable the system?
8. What compliance considerations apply (if any)?
