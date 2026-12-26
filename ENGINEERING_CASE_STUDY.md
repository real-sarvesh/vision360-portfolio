# Vision360 — engineering case study

**Project:** Vision360, an AI-assisted CCTV monitoring  
**Commercial status:** The intended commercial rollout was not completed.

## 1. Problem

Conventional CCTV deployments commonly record footage, leaving an operator to review video after an incident or manually watch camera feeds. Vision360 explored adding automated detection and configurable event workflows on top of existing camera infrastructure.

The initial target environments described in the project were factories, warehouses and other industrial facilities.

## 2. Product approach

The project followed a retrofit-first concept: use existing CCTV streams rather than requiring camera replacement. The system was organised into a separate video detection process, an application backend, a database, a desktop interface and response integrations.

This separation was intended to keep frame processing in the detection service while allowing the backend to make application-level decisions using event data.

## 3. Technical design

- **Detection:** YOLO-based person detection through OpenVINO. The documented detector is person-focused.
- **Camera monitoring:** Frame-based tamper checks and camera connectivity/health monitoring are described in the project documentation.
- **Backend:** FastAPI receives event information through a local webhook and handles application-level event/alert policy.
- **Persistence:** PostgreSQL stores application records and incident/alert history.
- **Desktop interface:** Tauri 2 with React and TypeScript.
- **Response integrations:** WhatsApp Cloud API and a siren workflow are described.

See [ARCHITECTURE.md](ARCHITECTURE.md) for component responsibilities and the event flow.

## 4. Engineering considerations

### Detection versus decision-making

A model detecting a person does not, by itself, establish that an intrusion occurred. The application must consider context such as configured zones, permitted schedules and confirmation/persistence rules. Keeping these concerns separate makes the system easier to reason about and helps avoid treating every raw detection as an actionable alert.

### Alert noise and transient failures

The project documentation describes multi-frame confirmation, per-camera cooldowns and sustain/debounce thresholds for camera state changes. These mechanisms are intended to reduce alerts caused by transient detections or brief connectivity interruptions. They do not eliminate false positives or guarantee a particular accuracy level.

### Evidence availability

The documented alert workflow can attach a video clip when continuous recording is enabled. The recording mode is documented as off by default; in that configuration, the workflow falls back to a still image where supported. Therefore, a video clip should not be promised for every alert.

### Hardware economics

The original business idea was a monthly subscription. The intended rollout did not proceed because edge hardware and ongoing deployment economics made the model difficult at the planned price point. This highlighted that a computer-vision product must account for hardware, installation, maintenance, support and operating costs in addition to software development.

## 5. Known gaps and constraints

- The documented detector is person-focused; fire/smoke classification was not implemented in that detector.
- The documented detector's person-only class filter is not evidence of vehicle detection.
- A camera redirected toward a different detailed scene is not necessarily detected by the documented tamper approach; the documented limitation focuses on blocked, blinded or blank views.
- WhatsApp free-form messaging is subject to Meta's 24-hour customer-service window; reaching recipients outside that window may require approved templates.
- Video-clip evidence depends on continuous recording being enabled.
- Commercial rollout was not completed.

## 6. Outcome and learning

Vision360 provided a substantial system-design and implementation exercise spanning computer vision, backend services, persistence, desktop UI and alert workflows. The commercial outcome was not a completed launch. The most important product lesson was that technical feasibility and business viability are separate questions: deployment hardware and support costs can make an otherwise useful software concept difficult to sell at the intended subscription price.

## 7. Contribution and evidence discipline

The project owner describes their role as Founder & Developer and says they built most of the project. Before using this case study in an interview, be prepared to identify exactly which modules, integrations, tests and design decisions you personally implemented. Do not present an entire subsystem as personally authored if your contribution was configuration, integration, evaluation or supervision.

This case study is based on the project README and details supplied by the project owner. It does not independently certify production readiness, customer deployment, performance, accuracy, uptime or commercial traction.
