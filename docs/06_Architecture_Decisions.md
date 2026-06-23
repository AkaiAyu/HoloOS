# Architecture Decisions

## ADR-001

### Background Service

HoloOS will run as a background service in the Windows system tray instead of functioning as a normal desktop application.

Reason:
- Faster startup
- Better user experience
- Lower resource usage
- Feels like a native Windows feature

---

## ADR-002

### Gesture Validation

All detected gestures must pass through a Gesture Processing Pipeline before triggering any action.

Reason:
- Prevent accidental gestures
- Improve stability
- Smooth noisy detections
- Support hold timers and confidence thresholds

---

## ADR-003

### Event-Driven Architecture

Modules communicate using an Event Bus rather than calling each other directly.

Reason:
- Loose coupling
- Easier maintenance
- Better scalability
- New features can be added without modifying existing modules