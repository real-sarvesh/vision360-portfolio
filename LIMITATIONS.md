# Vision360 — limitations and claims boundary

This file makes the public portfolio precise about what the project documentation supports and what it does not establish.

## Supported project descriptions

- AI-assisted CCTV monitoring concept for industrial environments.
- Separate detection service that sends event information to a FastAPI backend through a local webhook.
- YOLO-based, person-focused detection using an OpenVINO inference path.
- Application-level event/alert policy, PostgreSQL persistence and a Tauri/React/TypeScript desktop application.
- Documented work on configurable zones, schedules, camera tamper/health monitoring and response integrations.

## Documented technical constraints

1. **Person-focused detector:** The documented detector filters for the person class. Broader event-policy labels do not prove that separate models exist for those classes.
2. **Fire/smoke gap:** Fire/smoke classification was not implemented in the documented detector.
3. **Evidence mode:** Video clips require continuous recording. With recording disabled, the documented workflow falls back to still-image evidence where supported.
4. **Tamper scope:** The documented tamper approach does not guarantee detection when a camera is redirected toward another detailed scene; it focuses on blocked, blinded or blank views.
5. **WhatsApp policy:** Free-form WhatsApp messages are subject to Meta's 24-hour window. Approved templates may be required for outbound messages outside it.
6. **Commercial economics:** The planned subscription rollout was not completed because edge hardware and operating costs challenged the intended economics.


