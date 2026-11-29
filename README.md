

https://github.com/user-attachments/assets/c6127fa6-6739-4f2d-aeb9-7a619ecd0428



### Manufacturing Facility Digital Twin — Persistence & Database

> Industry-Sponsored Engineering Project (Gulfstream Aerospace)
> 
> Role: Persistence & Database Engineer

---

### Demo Video

https://github.com/user-attachments/assets/c6127fa6-6739-4f2d-aeb9-7a619ecd0428

Demonstrating real-time telemetry ingestion, asynchronous AI audit persistence, connection pool stress testing, and live analytics.

---

### Project Overview

The Manufacturing Facility Digital Twin monitors warehouse and shop-floor camera feeds in real time to detect vehicle-to-vehicle and vehicle-to-personnel collision risks (forklifts, AGVs, and workers) and dispatches automated safety evaluations using local/cloud LLMs.

My responsibility on the team was designing and building the Persistence and Database Layer—acting as the relational backbone between:

1. Upstream Computer Vision & Physics Engine: Calculates trajectory metrics such as Time to Closest Point of Approach and Distance at Closest Point of Approach at 15–30 FPS.
2. Downstream Asynchronous AI Pipeline: Evaluates high-risk events using multimodal LLMs (Gemma 4 / Gemini) to generate severity classifications, alarm triggers, and recommended safety actions.

---

### Decoupled Dual-Write Architecture

I designed a two-path dual-write architecture backed by PostgreSQL:

```text
[CV & Physics Engine] ────> [EventStore] ───────────────> [collision events]
                                      │                                  ▲
                                (Async Queue)                            │ 
                                      ▼                                  │
                               [AI Worker Queue]                         │
                                      │                                  │                               │
                                      ▼                                  │
                           [Audit Callback Handler] ────────> [AI analysis]
