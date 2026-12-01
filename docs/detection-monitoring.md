# Detection & Monitoring Strategy

## 1. Objective

The detection and monitoring strategy of Raspberry-Pi-Server is designed to
identify abnormal behavior, security-relevant events, and infrastructure
anomalies as early as possible.

The focus is defensive (blue team oriented):

* Detect unauthorized access attempts
* Identify suspicious authentication patterns
* Monitor service availability and system health
* Provide actionable alerts

---

## 2. Monitoring Architecture

The monitoring stack is built around:

* Metrics collection (Prometheus)
* Log aggregation (Loki + Promtail)
* Visualization and dashboards (Grafana)
* Alerting mechanisms (including Telegram notifications)

The architecture follows these principles:

* Centralized log visibility
* Minimal exposure of monitoring endpoints
* Separation between service metrics and security signals

---

## 3. Security-Relevant Signals

The following events are considered high-value detection signals:

### Authentication & Access

* Multiple failed SSH login attempts
* Authentication attempts outside expected patterns
* New or unexpected user sessions
* Privilege escalation attempts (sudo activity anomalies)

### Network Activity

* Repeated blocked firewall events
* Unexpected inbound traffic patterns
* VPN connection anomalies

### Container & Service Integrity

* Unexpected container restarts
* Service crashes
* Abnormal resource consumption (CPU / memory spikes)
* Changes in running container states

### System Integrity

* Critical system service failures
* Log anomalies indicating tampering attempts
* Unexpected configuration changes

---

## 4. Detection Approach

Detection is based on a combination of:

* Threshold-based alerts (e.g., repeated failed logins)
* Pattern-based log queries (Loki log filtering)
* Resource anomaly visibility via dashboards
* Manual periodic log review

The strategy prioritizes clarity over complexity. The goal is to maintain
high signal-to-noise ratio and avoid alert fatigue.

---

## 5. Alerting Philosophy

Alerts are:

* Actionable
* Minimal
* Context-aware

Each alert should answer:

1. What happened?
2. Why does it matter?
3. What should be checked?

Alert delivery includes secure notification channels to ensure rapid
operational awareness.

---

## 6. Threat Model Integration

The detection layer directly supports identified threats in the
[Threat Model](threat-model.md#threat-register):

* T1 (Unauthorized access) → SSH monitoring & authentication alerts
* T2 (Container exploitation) → Service integrity & container monitoring
* T3 (DoS) → Resource and availability monitoring
* T4 (Supply chain risk) → Runtime anomaly visibility
* T5 (Data loss or unavailability) → Database health checks & service availability

This ensures that monitoring is risk-driven rather than tool-driven.

---

## 7. Continuous Improvement

Detection rules and dashboards are periodically reviewed to:

* Reduce false positives
* Improve visibility on new risk areas
* Adapt to infrastructure evolution

The monitoring system is treated as a defensive control, not merely an
operational tool.

---

> Detection is not about collecting logs. It is about reducing time to detect
> (MTTD) and improving response readiness in a controlled, observable
> infrastructure environment.
