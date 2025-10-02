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

Team dashboards
- Q1 performance: box plot by week and p90 trend line; filters by version and network. Source: metrics/response_time_daily.
- Q2 stability: heatmap of crashes by screen × version and table of top stacktrace hashes. Source: metrics/crashes_by_screen.
- Q5 learning: funnel chart and daily completion rate over time. Source: metrics/course_completion_daily.
- Q6 emergency patterns: hourly histogram and day-of-week × hour heatmap. Source: metrics/emergency_time_histogram.


<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Design
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Implemented Functionalities
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Ethics Component
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
