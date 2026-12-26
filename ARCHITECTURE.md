# Vision360 — architecture overview

This document summarises the architecture described in the private project documentation. It is an explanatory portfolio document, not a deployment guide. It intentionally omits credentials, internal URLs, customer configuration, network topology and installation procedures.

## Component responsibilities

| Component | Responsibility | Technology documented |
|---|---|---|
| Camera input and frame pipeline | Read camera streams and provide frames to the detection pipeline | RTSP / FFmpeg-related processing |
| Detection service | Analyse frames; run person detection and camera tamper/health checks; emit confirmed events | Python, YOLO through OpenVINO |
| Local event webhook | Carry event information from the detection process to the application backend | HTTP webhook |
| Backend | Receive events, apply application-level alert policy, manage application data and coordinate configured responses | FastAPI, SQLAlchemy, Alembic |
| Database | Persist application records and incident/alert history | PostgreSQL |
| Desktop application | Provide the operator-facing application | Tauri 2, React, TypeScript |
| Response integrations | Deliver configured notifications and activate configured siren workflows | WhatsApp Cloud API; siren integration |

## Event flow

```mermaid
flowchart TD
    A[Existing CCTV / RTSP stream] --> B[Detection service]
    B --> C[Frame analysis]
    C --> D[YOLO person detection and camera checks]
    D --> E[Confirmed event information]
    E --> F[Local webhook]
    F --> G[FastAPI backend]
    G --> H[Application-level alert policy]
    H --> I[(PostgreSQL records)]
    H --> J[Configured response workflows]
    J --> K[WhatsApp notification]
    J --> L[Siren workflow]
    G --> M[Desktop application]
```

The detector and backend have distinct responsibilities. The detection service analyses camera frames and sends event information. The backend applies application-level event and alert policy, persists relevant records and coordinates configured response workflows. The desktop application is the operator-facing interface.

## Important design distinction

A person detection is not automatically an intrusion decision. Detection identifies a person in a frame. An intrusion alert additionally depends on application rules such as configured zones, schedules and event-confirmation/persistence logic.

## Alert-policy concepts documented

- A shared policy engine is described as governing automated response channels.
- Day/night schedules, critical-event bypass and manual override are part of the documented policy model.
- Multi-frame confirmation and cooldowns are used to reduce noisy repeat alerts.
- The README documents a default persistence configuration of 3 detections within an 8-frame window. Treat this as a documented default, not a universal performance guarantee.
- Camera tamper and offline events use sustain/debounce thresholds to avoid reacting to brief interruptions.

## Inference and hardware

The project documentation describes YOLO inference through OpenVINO, CPU by default, with GPU offload where available. Actual throughput and latency depend on the model, camera stream, hardware, configuration and workload. No general performance number is claimed here.

## Scope boundary

This public diagram is intentionally high-level. It does not disclose private endpoints, authentication details, deployment scripts, secrets, camera addresses, customer data or operational security controls.
