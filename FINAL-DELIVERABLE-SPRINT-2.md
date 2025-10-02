<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Business Questions

**Feedback note:**  
In Sprint 1, the question *“How many brigadists download the application per month?”* was our Type 1 (telemetry) question.  
Based on feedback, we changed it, since telemetry should focus on crashes, performance, and stability.  
We replaced it with *“What is the average response time of the app when loading emergency reports?”* as a valid Type 1 question.


| # | Question | Type | Rationale |
|---|-----------|------|-----------|
| 1 | What is the average response time of the app when loading emergency reports? | Type 1 – App’s telemetry | Monitors app performance by tracking how fast critical features (like emergency reports) load. This helps detect latency issues, optimize user experience, and ensure reliability under stress conditions. |
| 2 | Where do most crashes or app errors occur? | Type 1 – App’s telemetry | Identifies technical issues during the pilot phase, enabling the team to prioritize fixes and improve stability before broader deployment. |
| 3 | What certificates have I not completed yet? | Type 2 – Direct user experience improvement | Enhances user experience by giving brigadists a clear view of their progress and pending certifications, encouraging continuous engagement. |
| 4 | What has changed about the protocols since my last session? | Type 2 – Direct user experience improvement | Keeps brigadists updated with the latest procedures, reducing mistakes due to outdated information and improving readiness during emergencies. |
| 5 | How many people finish the courses? | Type 3 – New or updated features | Evaluates the effectiveness of the educational component of the app and measures user commitment to training, which is crucial for validating the learning features. |
| 6 | What are the most common times when emergencies occur? | Type 4 – Benefits from data | Provides actionable insights for planning brigadist shifts and allocating resources more effectively during critical hours. |

<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Analytics Pipeline
<img width="1043" height="402" alt="Screenshot 2025-10-01 at 8 14 15 PM" src="https://github.com/user-attachments/assets/757b4e20-6d33-488a-8ebf-ec4fdbc1fd90" />

### 2.1 Data Source

In our project, the brigadist mobile app serves as the main source of data, capturing both user interactions and system telemetry:

* App telemetry: response times, crashes, and error traces for monitoring stability.

* User interactions: course completions, certifications, and protocol consultations.

* Emergency interactions: reports submitted with timestamps, images, and geolocation from device sensors.

### 2.2 Ingestion and Integration

We designed ingestion to ensure reliable and consistent data flow from the app to our backend systems:

* REST API endpoints handle user activities such as certifications, course progress, and emergency reports.

* Message queues manage telemetry logs (response times, crashes) asynchronously

* Firebase REST API synchronizes notifications, protocol updates, and contextual tips in real time.

* JSON format is used for all events, providing a unified schema that simplifies the processing in the next layers.

### 2.3 Storage

Our storage layer combines relational and NoSQL databases:

* Relational DB (PostgreSQL) stores structured, critical data such as brigadist profiles, course completions, certifications, and emergency reports.

* NoSQL DB (Firebase Firestore) manages dynamic data like protocols, tips, and notifications, enabling real-time sync with the app.

### 2.4 Processing

The collected data is processed with **Python** and exposed through **FastAPI** endpoints. Crash signals are retrieved from **Firebase Crashlytics**. Each computation is scheduled (15-min, hourly, or daily) to keep dashboards and in-app views current.

**Why this setup**
- Python is used for deterministic, reproducible aggregations and straightforward statistical transforms (e.g., percentiles).
- FastAPI provides low-latency, typed endpoints so the app and dashboards can consume metrics in real time.
- Firebase Crashlytics serves as the authoritative source for native crash and non-fatal error signals.

---

#### Scheduling and orchestration (design choices)
- **15-minute jobs for latency metrics**: catches regressions close to release while limiting noise.  
  *Justification:* faster feedback loop reduces time-to-fix without overwhelming viewers with jitter.
- **Hourly jobs for crash and emergency temporal patterns**: balances stability and responsiveness.  
  *Justification:* crash clustering and hourly emergency patterns do not change minute-to-minute.
- **Daily jobs for learning funnels and protocol diffs**: aligns with human review and training cadence.  
  *Justification:* daily summaries are actionable for coordination and reporting.

All jobs are **idempotent** (re-running produces the same results) and **windowed** (operate on the last N hours/days), ensuring consistency after retries.


### 2.5 Presentation

Dashboards for the team and focused views in the app.

Q1. Average response time (box plot by week + p90 trend; filters: app version)
- Box plots expose distribution and outliers so tail latency is visible, not hidden by averages.
- The p90 trend aligns with user-perceived slowness and SLO practice, making regressions obvious.
- Weekly aggregation smooths noise but still shows post-release impacts.
- Version and network filters separate code issues from connectivity, clarifying ownership for fixes.

Q2. Where crashes or errors occur (heatmap screen × version + top stacktrace table)
- The heatmap highlights hotspots at the intersection of UI surface and release, improving triage.
- Cross-version layout shows if an issue is new, persistent, or a regression, informing rollback vs hotfix.
- A compact table of frequent stacktrace hashes turns the view into an actionable queue for engineers.
- Showing both rate and count prevents overreacting to small-sample spikes.

Q3. Certificates not yet completed (per-user checklist with continue CTA and “required” badge)
- A checklist reduces cognitive load by making next actions explicit and one tap away.
- Badges for “required” help users and coordinators prioritize compliance-critical items.
- Progress context (attempts, last activity) motivates completion and targets reminders.
- Sorting pending → completed keeps the view focused and reduces time to action.

Q4. Protocol changes since last session (“what’s new” feed with diffs and link to latest PDF)
- A change log summarizing what changed reduces the need to re-read entire documents.
- Version compare (from → to) supports auditability and “mark as read” to update user readiness.
- Severity tags (minor/major) and affected sections guide training focus before a shift.
- A single link to the latest file avoids outdated copies and ensures consistent reference.

Q5. Course completion (funnel and daily completion rate)
- The funnel reveals where learners drop off (start → in-progress → completed), guiding fixes to content, pacing, or reminders.
- Segmenting by course, cohort, or role identifies whether issues are universal or content-specific.
- The daily completion rate tracks impact of interventions and captures seasonality (exams, holidays).
- Presenting rate alongside counts prevents misinterpretation on low-volume days.

Q6. Common times for emergencies (hourly histogram + day-of-week × hour heatmap)
- The hourly histogram shows peak load windows for staffing and on-call schedules.
- The day-of-week × hour heatmap captures recurring patterns (e.g., weekend nights) for rota planning.
- Using rates per active users avoids bias from fluctuations in overall usage.
- Hourly bins balance actionability for scheduling with manageable noise.

Cross-cutting presentation choices
- Consistent axes, units, and target annotations (e.g., p90 threshold) support week-over-week comparison.
- Tooltips include sample size to avoid reacting to unstable segments.
- Color palettes remain readable for color-vision deficiencies and use restrained scales.
- Filters are limited to those that change decisions (version, course, cohort, role, location) to keep dashboards fast and scannable.


<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Design
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Implemented Functionalities
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Ethics Component
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
