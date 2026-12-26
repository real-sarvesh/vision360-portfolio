# Vision360 — AI-Assisted CCTV Monitoring Concept


Vision360 explores how existing CCTV infrastructure can be extended with computer-vision-based event detection and configurable alert workflows. The goal was to help operators notice selected events sooner, rather than relying only on reviewing recordings after an incident.

> This repository is a public portfolio overview. It intentionally excludes the proprietary Vision360 source code, deployment configuration, credentials, customer data and operational security details.

## The problem

Conventional CCTV systems are often used primarily for recording. When an incident occurs, someone may need to search through footage to understand what happened. Vision360 was designed to explore automated monitoring for selected events, such as a person appearing in a configured restricted area outside permitted hours.

## Architecture

The system is organised around a separate detection service and an application backend. The detection service analyses camera frames and sends event information to the backend through a local webhook. The backend handles application-level event/alert policy, persistence and configured response workflows.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the component breakdown and event-flow diagram.

## Technology areas

- **Computer vision:** YOLO-based person detection; OpenVINO inference path.
- **Backend:** Python, FastAPI, SQLAlchemy and Alembic.
- **Database:** PostgreSQL.
- **Desktop UI:** Tauri 2, React and TypeScript.
- **Video integration:** RTSP and FFmpeg-related processing.
- **Event workflows:** Configurable zones, schedules, confirmation/persistence rules and alert cooldowns.
- **Notifications/response:** Work involving WhatsApp Cloud API and a siren workflow.

## Selected capabilities explored

- Person detection with configurable zones and exclusion areas.
- After-hours intrusion rules based on configured schedules.
- Camera tamper and connectivity-health monitoring.
- Event records and auditable alert decisions.
- Configurable notification and siren workflows.
- Evidence handling, including snapshots and optional recorded clips.

Actual behaviour depends on configuration and deployment. This portfolio summary does not claim that every capability is production-validated or commercially deployed.

## Engineering case study

Read [ENGINEERING_CASE_STUDY.md](ENGINEERING_CASE_STUDY.md) for the problem framing, architecture choices, engineering considerations, business constraints and lessons learned.

## Limitations and accuracy

Read [LIMITATIONS.md](LIMITATIONS.md) for the documented feature gaps and claims that should not be made without further evidence. In particular, the documented detector is person-focused; fire/smoke classification was not implemented in that detector. Video-clip evidence depends on continuous recording being enabled.

## My contribution

I founded STARC Technologies and built Vision360 project. My work covered the overall product concept and implementation across the detection service, backend, database integration, desktop application and alert workflows. 
## Screenshots

screenshots are attached in screenshot folder and also you can visit starc-solutions.tech

## Repository contents

- [ARCHITECTURE.md](ARCHITECTURE.md) — high-level component responsibilities and event flow.
- [ENGINEERING_CASE_STUDY.md](ENGINEERING_CASE_STUDY.md) — project problem, design decisions, constraints and learning.
- [LIMITATIONS.md](LIMITATIONS.md) — claims boundary and public-release checklist.
- [PROJECT_FACTS.md](PROJECT_FACTS.md) — concise technical interview fact sheet.
