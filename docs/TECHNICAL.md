# Technical Research Findings

## Lock Integration

### Kwikset Halo Touchscreen (WiFi)

**No local API exists.** The Halo is cloud-only — all commands route through Kwikset's AWS infrastructure. The lock at its local IP does not expose any HTTP/MQTT/REST endpoints.

**Programmatic control via [aiokwikset](https://pypi.org/project/aiokwikset/)** (v0.6.2):
- Reverse-engineered async Python library
- Supports lock/unlock, state queries, battery level
- Real-time push updates via AWS AppSync WebSocket
- MFA support (SMS and TOTP)
- Automatic token refresh with persistence
- Latency: 2-5 seconds per command (cloud round-trip)

```python
from aiokwikset import API

async def unlock():
    api = API()
    await api.async_login("email", "password")
    user_info = await api.user.get_info()
    homes = await api.user.get_homes()
    devices = await api.device.get_devices(homes[0]['homeid'])
    device_info = await api.device.get_device_info(devices[0]['deviceid'])
    await api.device.unlock_device(device_info, user_info)
```

**Risks**: Undocumented API — Kwikset could break it. Actively maintained since 2022.

**Alternatives**:
- [Seam API](https://docs.seam.co/latest/device-and-system-integration-guides/kwikset-locks/) — Commercial, official Kwikset support, costs money
- [Homebridge plugin](https://github.com/TreehouseFalcon/homebridge-kwikset-halo) — TypeScript, same reverse-engineered API
- [Home Assistant integration](https://github.com/explosivo22/kwikset-ha)

**Matter**: Not available on the original Halo Touchscreen. Only the newer Halo Select models support Matter/Thread. No upgrade path.

### Yale + YRMZW2-US (Z-Wave)

Local control via Z-Wave JS UI WebSocket API. No cloud dependency.

```python
# Via Z-Wave JS UI WebSocket
ws.send(json.dumps({
    "command": "node.set_value",
    "nodeId": YALE_NODE_ID,
    "valueId": {"commandClass": 98, "property": "targetMode"},
    "value": 0  # 0=unsecured, 255=secured
}))
```

**Latency**: <1 second (local Z-Wave radio).

---

## Face Recognition Pipeline

### Recommended: InsightFace (buffalo_l model)

[InsightFace](https://github.com/deepinsight/insightface) provides detection + recognition in one package with GPU acceleration.

**Why InsightFace over alternatives?**
- `face_recognition` (dlib): Works but slower (~3 FPS with CNN on GPU)
- InsightFace SCRFD detector: Sub-2ms inference, better with varying angles/lighting
- Claude Vision API: **Cannot identify specific individuals** (policy limitation)

```python
import insightface
from insightface.app import FaceAnalysis
import numpy as np

app = FaceAnalysis(name='buffalo_l', providers=['CUDAExecutionProvider'])
app.prepare(ctx_id=0, det_size=(640, 640))

# Enrollment (once per person)
def enroll(name, image_path):
    img = cv2.imread(image_path)
    faces = app.get(img)
    if faces:
        known_embeddings[name] = faces[0].embedding

# Recognition (per frame)
def recognize(frame):
    faces = app.get(frame)
    for face in faces:
        for name, known_emb in known_embeddings.items():
            sim = np.dot(face.embedding, known_emb) / (
                np.linalg.norm(face.embedding) * np.linalg.norm(known_emb)
            )
            if sim > 0.4:  # threshold — tune per environment
                return name, sim
    return None, 0.0
```

**Performance**: 10-15 FPS on GPU, 2-5 FPS on CPU. Process every 3rd-5th frame.

**Resolution requirements**: Minimum 80x80px face region. Nest Doorbell at 1080p from 3-6 feet produces 200-400px faces — more than sufficient.

### RTSP Frame Capture

```python
import cv2, threading

class RTSPStream:
    def __init__(self, url):
        self.cap = cv2.VideoCapture(url)
        self.frame = None
        self.lock = threading.Lock()
        threading.Thread(target=self._reader, daemon=True).start()

    def _reader(self):
        while True:
            ret, frame = self.cap.read()
            if ret:
                with self.lock:
                    self.frame = frame

    def get_frame(self):
        with self.lock:
            return self.frame.copy() if self.frame is not None else None

stream = RTSPStream("rtsp://127.0.0.1:8554/nest-doorbell")
```

---

## Context Detection

### Recommended: Claude Vision API

Claude excels at scene understanding — detecting packages, dogs, occupied hands. Use after face match is confirmed (only called once per event, not per frame).

```python
import anthropic, base64

client = anthropic.Anthropic()

def detect_context(frame_jpeg_bytes):
    b64 = base64.standard_b64encode(frame_jpeg_bytes).decode("utf-8")
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": [
                {"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": b64}},
                {"type": "text", "text": (
                    "Analyze this doorbell camera image. "
                    "Is the person's hands occupied? Look for: "
                    "grocery bags, packages, dog leashes, children, boxes. "
                    'Respond JSON: {"hands_full": true/false, "reason": "brief", "confidence": 0.0-1.0}'
                )}
            ]
        }]
    )
    return response.content[0].text
```

**Latency**: 1-3 seconds. Acceptable — only called once after face match.
**Cost**: ~$0.003-0.005 per image with Sonnet. Negligible at a few calls/day.

**Alternative**: Local YOLOv8 for fast pre-filtering (sub-100ms), Claude for ambiguous cases.

---

## Token Generation + QR

### PyOTP (RFC 6238 TOTP)

```python
import pyotp, qrcode, io

def generate_token(user, secret):
    totp = pyotp.TOTP(secret, interval=30)
    token = totp.now()

    qr = qrcode.QRCode(version=1, box_size=10, border=2)
    qr.add_data(f"UNLOCK:{user}:{token}")
    qr.make(fit=True)

    buf = io.BytesIO()
    qr.make_image(fill_color="black", back_color="white").save(buf, format='PNG')
    return buf.getvalue(), token

def verify_token(qr_data, secrets):
    parts = qr_data.split(":")
    if len(parts) != 3 or parts[0] != "UNLOCK":
        return False, None
    user, token = parts[1], parts[2]
    if user not in secrets:
        return False, None
    totp = pyotp.TOTP(secrets[user], interval=30)
    return totp.verify(token, valid_window=1), user
```

### Recommended Token Design: Hybrid (Nonce + Timestamp + HMAC)

More secure than pure TOTP:
- QR encodes: `{nonce}:{timestamp}:{hmac(nonce + timestamp, shared_secret)}`
- Validation: HMAC matches + timestamp within 30s + nonce not in replay cache
- Replay-resistant without requiring precise time sync

---

## Push to Pixel Watch 3

### FCM Data Message → Standalone Wear OS App

The watch app receives a data message with the TOTP token and generates the QR locally.

**Server-side push:**
```python
from firebase_admin import messaging

def push_to_watch(device_token, user, token):
    message = messaging.Message(
        data={"action": "UNLOCK_QR", "user": user, "token": token,
              "expires": str(int(time.time()) + 90)},
        token=device_token,
        android=messaging.AndroidConfig(priority="high",
                                         ttl=timedelta(seconds=90)),
    )
    return messaging.send(message)
```

**Watch app reference**: [QRCodeDisplayWearOSApp](https://github.com/keithle888/QRCodeDisplayWearOSApp) — Kotlin Wear OS QR display.

**QR should fill the entire watch face** (384x384 physical pixels on Pixel Watch 3) for reliable camera reading.

---

## QR Reading from Doorbell Camera

### OpenCV QRCodeDetector

```python
detector = cv2.QRCodeDetector()

def scan_qr(frame):
    data, vertices, _ = detector.detectAndDecode(frame)
    if data:
        return data
    # Fallback: pyzbar
    from pyzbar.pyzbar import decode
    results = decode(frame)
    return results[0].data.decode('utf-8') if results else None
```

**QR resolution requirement**: Minimum 100x100px in frame. Pixel Watch 3 at 6-12 inches from doorbell at 1080p → 150-300px QR region. Tight but workable.

---

## End-to-End Latency Budget

| Step | Component | Latency |
|------|-----------|---------|
| Frame capture | go2rtc + OpenCV | ~50ms |
| Face recognition | InsightFace | 30-80ms/frame |
| Context detection | Claude Vision | 1-3 sec |
| Token + QR generation | PyOTP + qrcode | <10ms |
| Push to watch | FCM | 0.5-2 sec |
| User raises wrist | Human action | 2-5 sec |
| QR scan from camera | OpenCV | <100ms/frame (1-3s to get good read) |
| Lock command | aiokwikset (cloud) | 2-5 sec |
| **Total** | | **~8-18 seconds** |

---

## Dependencies (Ubuntu Server)

```bash
pip install insightface onnxruntime-gpu opencv-python-headless \
    aiokwikset pyotp qrcode pyzbar anthropic firebase-admin
```

---

## Similar Projects

- [FiDDL](https://github.com/CarterKekoa/FiDDL) — Nest Doorbell + face recognition + Nuki lock (no 2FA, no context detection)
- [arsfutura/smart-lock](https://github.com/arsfutura/smart-lock) — Modular face recognition lock
- [rtsp-face-recognition](https://github.com/Thamarai-Selvam/rtsp-face-recognition) — InsightFace + RTSP streams

---

## Sources

- [aiokwikset PyPI](https://pypi.org/project/aiokwikset/)
- [kwikset-ha GitHub](https://github.com/explosivo22/kwikset-ha)
- [InsightFace GitHub](https://github.com/deepinsight/insightface)
- [PyOTP GitHub](https://github.com/pyauth/pyotp)
- [QRCodeDisplayWearOSApp](https://github.com/keithle888/QRCodeDisplayWearOSApp)
- [Claude Vision Docs](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [FCM on Wear OS](https://developer.android.com/training/wearables/data/network-communication)
