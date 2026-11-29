### Manufacturing Facility Digital Twin — Persistence & Database

> Industry-Sponsored Engineering Project (Gulfstream Aerospace)
> Role: Persistence & Database Engineer

---

### Demo Video

https://github.com/user-attachments/assets/YOUR-UPLOADED-VIDEO-ID

Demonstrating real-time telemetry ingestion, asynchronous AI audit persistence, 20-thread connection pool stress testing, and live `psql` analytics.

---

### Project Overview

The Manufacturing Facility Digital Twin monitors warehouse and shop-floor camera feeds in real time to detect vehicle-to-vehicle and vehicle-to-personnel collision risks (forklifts, AGVs, and workers) and dispatches automated safety evaluations using local/cloud LLMs[span_4](start_span)[span_4](end_span).

My responsibility on the team was designing and building the Persistence and Database Layer—acting as the relational backbone between[span_5](start_span)[span_5](end_span):

1. Upstream Computer Vision & Physics Engine: Calculates trajectory metrics such as Time to Closest Point of Approach and Distance at Closest Point of Approach at 15–30 FPS[span_6](start_span)[span_6](end_span).
2. Downstream Asynchronous AI Pipeline: Evaluates high-risk events using multimodal LLMs (Gemma 4 / Gemini) to generate severity classifications, alarm triggers, and recommended safety actions[span_7](start_span)[span_7](end_span).

---

### Decoupled Dual-Write Architecture

I designed a two-path dual-write architecture backed by PostgreSQL[span_8](start_span)[span_8](end_span):

```text
[CV & Physics Engine] ────> [EventStore] ───────────────> [collision events]
                                      │                                  ▲
                                (Async Queue)                            │ 
                                      ▼                                  │
                               [AI Worker Queue]                         │
                                      │                                  │                               │
                                      ▼                                  │
                           [Audit Callback Handler] ────────> [AI analysis]
