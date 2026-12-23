# Plant Disease Robot

A computer vision prototype connecting a camera, a Python detection service and a React monitoring dashboard. The repository includes prediction and control logic. It does not establish field accuracy, autonomous navigation performance or reductions in pesticide use.

[Dashboard](src/components/Dashboard.jsx) · [Vision service](backend/app.py) · [Web client](src/services/firebase.js)

## Architecture

```mermaid
flowchart LR
  Camera --> OpenCV --> YOLO["YOLO · best.pt"]
  YOLO --> Flask["Flask service"]
  Flask -->|video and status| React["React dashboard"]
  Flask -->|detection state| DB[("Firebase Realtime Database")]
  DB -->|telemetry| React
```

| Component | Responsibility |
| --- | --- |
| backend/app.py | Frame processing, detection logic, streaming and database requests |
| src/components/Dashboard.jsx | Video, connection status and telemetry |
| src/services/firebase.js | Web client initialization |
| src/components/ManualControl.jsx | Control interface |

The dashboard reads voltage and current values from Firebase. The backend writes relay state separately. The Flask service exposes `GET /video_feed` for video and `GET /status` for service state. A prediction alone cannot establish that any physical action occurred.

## Review the frontend locally

Use Node.js 22.12+ and npm. From the repository root, run the following to check the frontend build without starting the hardware service.

```powershell
npm ci
npm run lint
npm run build
```

The output is in `dist/`. Keep devices disconnected. Before running the dashboard, replace project-specific settings with an isolated test configuration and use mock telemetry. Never bundle an Admin SDK credential in the browser.

## Backend and deployment limits

The backend imports Flask, Flask-CORS, OpenCV, NumPy, Requests and Ultralytics. It expects a camera, trusted weights and a Firebase connection. This repository needs a tested dependency lockfile and isolated simulation mode before a reproducible demo can be provided. Keep the service off the public internet.

## Verification plan

- Use recorded, authorized sample frames with devices disconnected. Capture a labeled prediction and an empty frame.
- Test camera loss, unavailable telemetry and stale data with simulated inputs. Check that failure states are displayed and no hardware calls occur.
- Publish a screenshot with synthetic telemetry and no private URLs or identifiers. Record model version, dataset provenance and metrics before making performance claims.

Sumant Shet
