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
### 2.5 Presentation

Dashboards for the team and focused views in the app.

Q1. Performance (box plot by week + p90 trend with filters by version and network)
- Box plots expose distribution, spread, and outliers; averages hide tail latency.
- The p90 trend aligns with SLO practice and correlates with user-perceived slowness.
- Weekly aggregation reduces noise while keeping post-release regressions visible.
- Filtering by version and network separates code regressions from connectivity issues, clarifying ownership for fixes.

Q2. Stability (heatmap of crashes by screen × version + table of top stacktrace hashes)
- The heatmap surfaces hotspots at the intersection of UI surface and release.
- Cross-version comparison shows if an issue is new, persistent, or regressed, informing rollback vs. hotfix.
- A short table of frequent stacktraces makes the view actionable for engineers.
- Combining rate-based coloring with absolute counts prevents misreading small-n spikes.

Q5. Learning (funnel chart + daily completion rate)
- The funnel reveals where users drop off (start → in-progress → completed), guiding changes to content, pacing, or nudges.
- Segmenting the funnel by course or cohort distinguishes universal vs. content-specific problems.
- The daily completion rate trend tests whether interventions worked and captures seasonality.

Q6. Emergency patterns (hourly histogram + day-of-week × hour heatmap)
- The hourly histogram highlights peak load periods for staffing and on-call planning.
- The day-of-week × hour heatmap captures recurring temporal structure (e.g., weekend nights).
- Using counts or rates per active users avoids bias from usage fluctuations.
- Hourly bins balance actionability for scheduling with manageable noise.

Cross-cutting presentation choices
- Consistent axes and target annotations (e.g., p90 threshold) enable trustworthy comparisons.
- Tooltips with sample size reduce overreactions to low-volume segments.
- Colorblind-safe palettes and restrained scales keep attention on the main signals.
- Filters are limited to those that change decisions (version, network, course, cohort, location)


<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Design
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Implemented Functionalities
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Ethics Component
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
