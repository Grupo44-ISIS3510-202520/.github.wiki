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
| 6 | How often do users use the Use current location button, and how long does it take them to fill out the report? | Type 2 – Direct user experience improvement | This question helps evaluate the efficiency and usability of the emergency reporting process. By analyzing how often users use the “Use current location” button and the time it takes to complete a report, we can identify if the feature is intuitive and effective during stressful situations. If users rarely use it or take too long, it may indicate design or accessibility issues that delay response times, which is critical in emergencies. |

<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Analytics Pipeline
<img width="1088" height="285" alt="Screenshot 2025-10-04 at 6 24 38 PM" src="https://github.com/user-attachments/assets/c1ef5381-e5bd-4d86-a11b-3000b55f9d32" />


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

* NoSQL DB (Firebase Firestore) manages dynamic data like protocols, tips, and notifications, enabling real-time sync with the app.

### 2.4 Processing

Crash signals are retrieved from **Firebase Crashlytics**. Each computation is scheduled hourly and daily to keep dashboards and in-app views current.

**Why this setup**
- Firebase Crashlytics serves as the authoritative source for native crash and non-fatal error signals.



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
- The p90 trend aligns with user-perceived slowness.
- Weekly aggregation smooths noise but still shows post-release impacts.
- Version filters clarify the source of errors.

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
- Version compare (from -> to) supports auditability and “mark as read” to update user readiness.
- Severity tags (minor/major) and affected sections guide training focus before a shift.
- A single link to the latest file avoids outdated copies and ensures consistent reference.

Q5. Course completion (funnel and daily completion rate)
- The funnel reveals where learners drop off (start -> in-progress -> completed), guiding fixes to content, pacing, or reminders.
- Segmenting by course, cohort, or role identifies whether issues are universal or content-specific.
- The daily completion rate tracks impact of interventions and captures seasonality (exams, holidays).
- Presenting rate alongside counts prevents misinterpretation on low-volume days.

Q6. Common times for emergencies (hourly histogram + day-of-week × hour heatmap)
- The hourly histogram shows peak load windows for staffing and on-call schedules.
- The day-of-week × hour heatmap captures recurring patterns (e.g., weekend nights).
- Using rates per active users avoids bias from fluctuations in overall usage.
- Hourly bins balance actionability for scheduling with manageable noise.

Cross-cutting presentation choices
- Consistent axes, units, and target annotations (e.g., p90 threshold) support week-over-week comparison.
- Tooltips include sample size to avoid reacting to unstable segments.
- Color palettes remain readable for color-vision deficiencies and use restrained scales.
- Filters are limited to those that change decisions (version, course, cohort, role, location) to keep dashboards fast and scannable.


<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Design

### MVVM — Overview (System context)
```mermaid
flowchart LR
  subgraph Users
    U1[Students and Professors]
    U2[Brigadists]
    U3[Analytics Leader]
  end

  subgraph Mobile Apps
    AOS[Android App Kotlin]
    IOS[iOS App Flutter]
  end

  subgraph Backend
    API[FastAPI Service]
    JOBS[Python Analytics Jobs]
    FS[Firebase Firestore]
  end

  CR[Firebase Crashlytics]

  U1 --> AOS
  U1 --> IOS
  U2 --> AOS
  U2 --> IOS
  U3 --> AOS
  U3 --> IOS

  AOS <---> API
  IOS <---> API
  API <--> FS

  AOS --> CR
  IOS --> CR
  CR --> JOBS
  FS --> JOBS
  JOBS --> FS
```

Using MVVM in Android or mobile development provides a clear separation of concerns by dividing the app into the Model, View, and ViewModel layers, which helps keep UI code clean and focused on presentation while business logic and state management reside in the ViewModel. This separation improves testability since ViewModels are independent of Android framework components, allowing for easier unit testing. MVVM also enhances lifecycle management by keeping the ViewModel alive during configuration changes, reducing bugs and redundant data loading. It supports reactive and modular UI design through data binding or Jetpack Compose’s state management, ensuring the UI stays in sync with underlying data without excessive boilerplate.
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
### MVVM in Android (Kotlin) — Packages and dependencies
```mermaid
classDiagram
  direction LR

  class ui {
    +Screens
    +Adapters
    +Navigation
  }

  class viewmodel {
    +ViewModels
    +State data classes
    +Events sealed classes
  }

  class domain {
    +UseCases
    +Entities
  }

  class data {
    +Repositories
    +Mappers DTO <-> Domain
  }

  class datasource_local {
    +Cache encrypted
    +OfflineQueue
    +Prefs
    +FileStore
  }

  class datasource_remote {
    +HttpClient
    +ApiService FastAPI
  }

  class core {
    +DI
    +Result types
    +OpId idempotency
    +Clock
  }

  ui --> viewmodel
  viewmodel --> domain
  domain --> data
  data --> datasource_local
  data --> datasource_remote
  ui --> core
  viewmodel --> core
  data --> core
```

--------------------------------
### MVC in iOS (Flutter) — Feature structure
```mermaid
flowchart TB
    %% ===== View Layer =====
    subgraph V["View Layer - UI"]
        A1["ProfileScreen, TrainingScreen, LoginScreen, EmergencyDashboardScreen"]
        A2["BlocBuilder / BlocConsumer - rebuilds UI when state changes"]
    end

    %% ===== Controller Layer =====
    subgraph C["Controller Layer - Cubit and Bloc"]
        B1["ProfileCubit, TrainingCubit, AuthCubit, EmergencyReportCubit"]
        B2["BlocProvider - injects Cubits into widget tree"]
    end

    %% ===== Model Layer =====
    subgraph M["Model Layer - Domain and Data"]
        M1["Repositories: ProfileRepository, TrainingRepository, ReportRepository"]
        M2["Models: BrigadistProfile, TrainingCard, TrainingProgress"]
        M3["Services: LocationService, AnalyticsService"]
    end

    %% ===== External Systems =====
    subgraph EX["External Services"]
        F1["Firebase Auth"]
        F2["Firebase Analytics"]
        F3["Geolocator API"]
    end

    %% ===== Data and Control Flow =====
    A1 -->|"User interaction - tap or submit"| B1
    B1 -->|"Business logic and state management"| M1
    B1 -->|"Logs and telemetry"| M3
    M1 -->|"Reads and writes data"| EX
    M3 -->|"External events"| EX
    EX -->|"Async responses and data updates"| M1
    M1 -->|"Updated data returned"| B1
    B1 -->|"New state emitted"| A2
    A2 -->|"UI rebuilds and updates"| A1


```

The rationale behind using MVC lies in its clear separation of responsibilities: the Model manages data and business logic, the View handles presentation and user interaction, and the Controller acts as the mediator that coordinates between them. This triadic structure simplifies debugging and testing by isolating concerns, and it allows designers and developers to work in parallel without stepping on each other’s code.
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
### Read flow — Emergency feed (cache + refresh + telemetry)
```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant V as View UI
  participant VM as ViewModel
  participant UC as UseCase GetEmergencyFeed
  participant REP as Repository
  participant L as LocalDS Cache
  participant R as RemoteDS FastAPI
  participant TEL as Telemetry
  participant CR as Crashlytics

  U->>V: Open Emergency screen
  V->>TEL: start_timing feed_load_start
  V->>VM: onAppear

  VM->>UC: execute
  UC->>REP: getFeed

  alt Cache hit
    REP->>L: read
    L-->>REP: cached list
    REP-->>UC: cached list
    UC-->>VM: Success cached
    VM-->>V: Render cached
  end

  REP->>R: GET /emergencies
  R-->>REP: 200 JSON
  REP->>L: write cache
  REP-->>UC: fresh list
  UC-->>VM: Success fresh
  VM-->>V: Render fresh

  V->>TEL: end_timing feed_load_end -> duration_ms
  VM->>CR: breadcrumb on non fatal errors
```

--------------------------------
### Write flow — SOS submission (offline first with idempotency)
```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant V as View UI
  participant VM as ViewModel
  participant UC as UseCase SubmitSOS
  participant REP as Repository
  participant L as LocalDS Queue
  participant R as RemoteDS FastAPI
  participant CR as Crashlytics

  U->>V: Tap SOS
  V->>VM: onSOSClicked payload
  VM->>UC: execute payload
  UC->>REP: submit payload op_id

  alt No network
    REP->>L: enqueue op_id payload
    L-->>REP: queued
    REP-->>UC: Ack local
    UC-->>VM: Queued
    VM-->>V: Local confirmation
  else Online
    REP->>R: POST /incidents op_id
    R-->>REP: 201 Created incident_id
    REP-->>UC: Success incident_id
    UC-->>VM: Success
    VM-->>V: Navigate to incident
  end

  VM->>CR: log non fatal on repeated failure
```

--------------------------------
### ViewModel states — Emergencies
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Loading : onAppear
  Loading --> Loaded_Cached : cache hit
  Loading --> Loaded_Fresh : remote ok
  Loading --> Error : remote fail
  Idle --> Offline_Queued : SOS no network
  Offline_Queued --> Synced : retry ok
  Synced --> Loaded_Fresh
  Error --> Loading : retry
  Loaded_Cached --> Loaded_Fresh : refresh
  Loaded_Fresh --> [*]
```

--------------------------------
### Telemetry hook — Performance measurement
```mermaid
flowchart TB
  A[UI onAppear] --> B[start timing feed_load_start]
  B --> C[ViewModel load]
  C --> D[UseCase to Repository]
  D --> E[Cache then Remote]
  E --> F[ViewModel Success]
  F --> G[UI render]
  G --> H[end timing feed_load_end]
  H --> I[Log duration_ms app_version network]
```

--------------------------------
### Feature dependency map (MVVM)
```mermaid
flowchart LR
  subgraph Protocols Feature
    PV[View] --> PVM[ViewModel]
    PVM --> PUC[UseCases]
    PUC --> PREP[Repository]
    PREP --> PLOC[LocalDS]
    PREP --> PREM[RemoteDS]
  end

  subgraph Training Feature
    TV[View] --> TVM[ViewModel]
    TVM --> TUC[UseCases]
    TUC --> TREP[Repository]
    TREP --> TLOC[LocalDS]
    TREP --> TREM[RemoteDS]
  end

  subgraph Emergency Feature
    EV[View] --> EVM[ViewModel]
    EVM --> EUC[UseCases]
    EUC --> EREP[Repository]
    EREP --> ELOC[LocalDS]
    EREP --> EREM[RemoteDS]
  end
```
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Patterns - Kotlin

### Singleton
```mermaid
flowchart LR
    subgraph App[MainActivity / AppScope]
        NavHost[NavHost]
        BN[[<<singleton>> BottomNav]]
    end

    subgraph UI[UI Layer]
        SS[[StandardScreen]]
        P1[EmergencyScreen]
        P2[TrainingScreen]
        P3[ProtocolsScreen]
        P4[AlertsScreen]
        P5[ProfileScreen]
    end

    BN -- select route --> NavHost
    NavHost -- shows--> P1
    NavHost -- shows --> P2
    NavHost -- shows --> P3
    NavHost -- shows --> P4
    NavHost -- shows --> P5

    P1 --> SS
    P2 --> SS
    P3 --> SS
    P4 --> SS
    P5 --> SS

```

In this project, the Singleton pattern is used to provide a single, consistent instance of shared components across the application. One important example is the StandardScreen utility class, which is reused by multiple screens such as ProtocolsScreen, AlertsScreen, EmergencyScreen, and ProfileScreen. Instead of duplicating UI logic for the top bar and scaffolding in every screen, StandardScreen acts as a centralized, reusable component.

### Builder
```mermaid
classDiagram
    direction LR

    class Report {
        -String type
        -String place
        -String? time
        -String description
        -Boolean followUp
        -String? imageUri
        -String? audioUri
    }

    class ReportBuilder {
        -String type
        -String place
        -String? time
        -String description
        -Boolean followUp
        -String? imageUri
        -String? audioUri
        +setType(String): ReportBuilder
        +setPlace(String): ReportBuilder
        +setTime(String?): ReportBuilder
        +setDescription(String): ReportBuilder
        +setFollowUp(Boolean): ReportBuilder
        +setImageUri(String?): ReportBuilder
        +setAudioUri(String?): ReportBuilder
        +build(): Report
    }

    class SubmitReportUseCase {
        +invoke(report: Report): Result<Boolean>
    }

    class ReportViewModel {
        -submitReportUseCase: SubmitReportUseCase
        +submitReport(...): void
    }

    ReportBuilder --> Report : "build() creates"
    ReportViewModel --> ReportBuilder : "uses to construct Report"
    ReportViewModel --> SubmitReportUseCase : "calls"
    SubmitReportUseCase --> Report : "receives"
```

The Builder Pattern was implemented to handle the creation of complex Report objects that include optional attributes such as images, audio files, and timestamps, ensuring clarity and immutability. Instead of passing multiple nullable arguments through a long constructor, the builder provides a fluent and expressive API to define only the relevant data for each report.

## Architectural Patterns - Kotlin

### Observer
```mermaid
sequenceDiagram
  autonumber
  participant User
  participant FirebaseAuth as FirebaseAuth (session source)
  participant AuthClient as FirebaseAuthClient (callbackFlow)
  participant VM as AuthViewModel (StateFlow)
  participant Gate as AuthGate (Composable)
  participant Nav as NavController

  User->>FirebaseAuth: Sign in / Sign out / Register
  FirebaseAuth-->>AuthClient: onAuthStateChanged(User | null)
  AuthClient-->>VM: emit Flow<FirebaseUser?>
  VM-->>Gate: expose StateFlow<FirebaseUser?>
  alt user == null
    Gate->>Nav: navigate("login") with popUpTo(root, inclusive)
  else user != null
    Gate->>Nav: navigate("home") with popUpTo(root, inclusive)
  end
```

In this project, the Observer pattern is applied to authentication to decouple the UI from the session’s source of truth. FirebaseAuth emits session changes; a dedicated FirebaseAuthClient adapts those callbacks into a cold Flow using callbackFlow; the AuthViewModel exposes a stable StateFlow that the UI can observe; and an AuthGate (Composable) reacts to that state to drive navigation between Login and Home. This approach eliminates active polling or ad-hoc flags in the UI, improves testability (the ViewModel is framework-light), and prevents common post–sign-out issues (like returning to protected screens via the back button) by clearing the back stack on each transition. Lifecycle and routing remain aligned because screen changes are a direct consequence of observable session events rather than scattered imperative logic.
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Architectural Patterns - Flutter

### Repository
```mermaid
classDiagram
direction LR

%% ==== INTERFACES (ABSTRACTIONS) ====
class ProfileRepository {
  <<interface>>
  +Future<BrigadistProfile> getProfile()
  +Future<void> setAvailability(bool available)
}

class TrainingRepository {
  <<interface>>
  +Future<List<TrainingCard>> getCards()
  +Future<List<TrainingProgress>> getProgress()
  +Future<void> start(String cardId)
}

class ReportRepository {
  <<interface>>
  +Future<void> createEmergencyReport(
      type,
      placeTime,
      description,
      isFollowUp,
      protocolQuery,
      latitude?,
      longitude?,
      userId?,
      createdAt?
  )
}

%% ==== IMPLEMENTATIONS ====
class InMemoryProfileRepository {
  -BrigadistProfile _p
  +Future<BrigadistProfile> getProfile()
  +Future<void> setAvailability(bool available)
}

class InMemoryTrainingRepository {
  -List<TrainingCard> _cards
  -List<TrainingProgress> _progress
  +Future<List<TrainingCard>> getCards()
  +Future<List<TrainingProgress>> getProgress()
  +Future<void> start(String cardId)
}

class ReportRepositoryFirebase {
  +Future<void> createEmergencyReport(...)
}

%% ==== RELATIONSHIPS ====
ProfileRepository <|.. InMemoryProfileRepository
TrainingRepository <|.. InMemoryTrainingRepository
ReportRepository <|.. ReportRepositoryFirebase
```
In this project, the Repository Pattern is used to separate data access logic from the application’s business logic. Each module (such as Training, Profile, and Emergency Reports) defines its own abstract repository interface, which is implemented by specific classes like InMemoryTrainingRepository or InMemoryProfileRepository. This approach allows the app to fetch or modify data consistently across different sources (e.g., mock, local, or remote) while keeping the Cubit and UI layers independent from how data is stored or retrieved.


### Observer
```mermaid
sequenceDiagram
    participant User
    participant FirebaseAuth as FirebaseAuth (Auth Stream)
    participant LocationService as LocationService (Position Stream)
    participant Cubit as Bloc/Cubit (State Stream)
    participant UI as Flutter UI (BlocBuilder / StreamBuilder)

    User->>FirebaseAuth: Sign in / Sign out
    FirebaseAuth-->>UI: authStateChanges() emits User or null
    UI->>Cubit: Initialize with repositories and services

    LocationService-->>Cubit: getPositionStream() emits Position updates
    Cubit-->>UI: emit() new state (availability toggled)

    UI-->>User: Updates view (e.g. switches availability / navigates)
```
In this project, the Observer Pattern is used to enable real-time updates between data sources, business logic, and the user interface. Components like FirebaseAuth, LocationService, and the Cubits act as subjects that emit asynchronous streams (authStateChanges(), getPositionStream(), and emit()). The UI layer observes these streams through widgets such as StreamBuilder and BlocBuilder, automatically reacting to state changes without manual refreshes.
This pattern ensures a reactive architecture where authentication, location, and state transitions remain synchronized, enhancing responsiveness and user experience.

### CUBIT pattern

```mermaid
flowchart TD
    A[User Interaction - tap, switch, button] --> B[UI Layer: BlocBuilder or BlocConsumer]
    B --> C[Cubit or BLoC - Business Logic]
    C -->|emit new State| B
    C --> D[Repository Interface]
    D --> E[Data Source - Mock, Firebase, or API]
    E --> D

```
In the Brigade App, the Cubit pattern is applied as a lightweight form of the BLoC (Business Logic Component) architecture to manage how screens like Profile and Training react to user actions and backend updates.
Each Cubit (e.g., ProfileCubit, TrainingCubit) serves as a mediator between the UI and data repositories, isolating the business logic from presentation concerns.
When the user interacts with the interface, the Cubit processes the event, requests data from the corresponding repository, and then emits a new state, which automatically updates the UI through BlocBuilder, exemplifying the Observer pattern.
Internally, each Cubit models its own set of UI states (loading, ready, error), illustrating the State pattern.
This combination ensures a reactive flow where user actions, data updates, and UI rendering remain synchronized, achieving a clean and maintainable separation of concerns.

<!-- --------------------------------------------------------------------------------------------------------------------------------- -->

## Implemented Functionalities
## **FLUTTER: Maria Luisa, Karen, Jenifer**
### a. 1 functionality that uses at least one sensor in the phone:
* Report with GPS
This functionality uses the phone’s location sensor (GPS) to automatically capture the user’s current position when reporting an emergency. By tapping the “Use current location” button, the app retrieves precise coordinates, reducing manual input and saving time during critical moments. This feature ensures that brigade members and emergency responders can quickly locate the incident, even if the user is under stress or unable to describe their exact location.
[video gps sensor](https://youtu.be/IP5OiNshUuY)

### b. 1 functionality that answers type 2 questions.
BQ 3 and 5:
A progress view was implemented within the Training module to display completed and pending certificates for each brigadist. This allows users to easily identify which courses remain and continue their training directly in the app, improving clarity and engagement with their learning journey. This has a log which is integrated to Firebase analytics so we can later analyze globally which courses get completed the most.
[video](https://youtu.be/99Mp_fgUddk)

BQ 4 (_What has changed about the protocols since my last session?_)
This type 2 question keeps brigadists updated with the latest procedures, reducing mistakes due to outdated information and improving readiness during emergencies. By providing a visual indication for when content is updated, the user will be able to properly identify the protocols they need to review to be up-to-date wiith their knowledge. Anytime a protocol is updated, its version will be updated as well. By comparing the latest version of the protocol to the latest version the user has accessed, the app will be able to identify when it needs to show its 'NEW' badge. 

BQ 6 (_How often do users use the Use current location button, and how long does it take them to fill out the report?)_
This question helps evaluate the efficiency and usability of the emergency reporting process. By analyzing how often users use the “Use current location” button and the time it takes to complete a report, we can identify if the feature is intuitive and effective during stressful situations. If users rarely use it or take too long, it may indicate design or accessibility issues that delay response times, which is critical in emergencies.
We used firebase analytics to meausure this question:
[BQ 6 - type 2](https://youtu.be/h5xPSk4mMdU)

### c. 1 functionality that is context aware.
A location-based system was added to automatically toggle the “Available now” status when the brigadist is within the university campus and disable it when they leave. This feature uses geolocation to minimize manual input and keep brigadist availability updated in real time.
[video](https://youtu.be/vIgS6FGL81E)
### d. 1 functionality that is considered smart features.
AI-Powered Emergency Instructions (OpenAI)
We added a button that generates clear, concise steps for the selected emergency type (e.g., fire, fainting). The app sends the incident type to OpenAI, receives 4–6 immediate, prioritized actions, and then reads them aloud using text-to-speech.
This feature helps users stay calm and know what to do in the first critical minutes offering simple, sequential guidance to accelerate initial response. It complements official protocols and medical care, reducing uncertainty in high-stress situations.

[smart feature - openai api (AI instructions)](https://youtu.be/_cykjKGv8GM)
### e. 1 functionality that allows users authentication.
We implemented email/password authentication using Firebase Auth. Users can create an account, sign in, sign out, and reset their password. An Auth Gate listens to the session state (authStateChanges) to route new users to Login and authenticated users straight to the Dashboard. Sessions persist across app restarts, and a global Sign out action clears the session and returns to Login.
[authentication log in with firebase](https://youtu.be/xGh7Cijwclw)
### f. 1 functionality that uses external services. (One functionality different form authentication should be connected to the backend)
We connected the app to Cloud Firestore using a clean Repository pattern. A ReportRepository interface defines the operations (e.g., createEmergencyReport), and a FirebaseReportRepository implements them with Firestore writes to the reports collection. Each report includes user uid, type, description, isFollowUp, protocolQuery, GPS coordinates (latitude, longitude), and a createdAt timestamp.

Repositories are injected and consumed by our BLoC/Cubit, keeping UI, business logic, and data access decouple. The result is a data layer ready for future features and analytics.
[video gps sensor (in this video is the firestore)](https://youtu.be/IP5OiNshUuY)

## **KOTLIN: Mario, David, Ivan**
### a. 1 functionality that uses at least one sensor in the phone.
The microphone feature in the app allows users to record and attach short audio clips as part of their emergency reports.
This functionality leverages the device’s built-in microphone through the Android MediaRecorder API to capture voice notes or ambient sound evidence.
The recordings are temporarily stored in the app’s cache directory and then uploaded to Firebase Storage as .mp3 files when the user submits the report.
A secure URI is generated for each uploaded file, which is linked to the corresponding report document in Firebase Firestore, ensuring data traceability and accessibility for authorized roles (e.g., coordinators or administrators).


<img width="382" height="854" alt="image" src="https://github.com/user-attachments/assets/d616052e-8949-4296-85bd-32833832dba9" />

### a.2 

Functionality that uses at least one phone sensor — “On-campus user counter”
This feature leverages the device’s location sensor (FusedLocation/GPS) to derive a privacy-preserving on-campus presence signal and expose a live counter of brigadists currently on campus. Presence is computed on-device against a versioned polygon geofence (Remote Config/Firestore), gated by accuracy and short dwell filters to avoid flicker and GPS noise; only a boolean presence + timestamp is published (no raw coordinates). A lightweight background job throttles updates and queues them offline for eventual sync to save battery and remain reliable without connectivity. On the backend, a rolling window (e.g., last 5–10 minutes) aggregates presence heartbeats to produce the “X brigadists on campus now” metric shown as a badge in Profile and the Emergency Dashboard. The counter boosts situational awareness for coordinators and responders while honoring privacy (aggregate only, no per-user map), and it doubles as a health signal for operations via non-PII analytics (transition latency, false-toggle rate, version breakdown) to catch regressions early.


![WhatsApp Image 2025-10-05 at 6 53 38 AM (1)](https://github.com/user-attachments/assets/1e04e39f-c518-4a62-a960-1a41fd800a3d)
![WhatsApp Image 2025-10-05 at 7 08 48 AM (1)](https://github.com/user-attachments/assets/b763fdaf-39e9-4e6c-8e98-d3646fa8caad)


### b. 1 functionality that answers type 2 questions.

The implemented functionality answers the question “What has changed about the protocols since my last session?” by displaying a dynamic update banner that informs brigadists when new or modified protocols are available. This feature directly improves the user experience by ensuring that users stay informed about the latest emergency procedures, reducing errors caused by outdated information and reinforcing their preparedness during critical situations.

### b. 2 “On-campus” presence (and live counter)

This functionality directly answers Type-2 questions that improve the user experience in the moment: “Am I on campus right now?” and, in aggregate, “How many brigadists are currently on campus?” The app derives a privacy-preserving on-campus signal on-device using a versioned geofence (polygon in Remote Config/Firestore) with accuracy and short dwell filters, then surfaces the result prominently in the Profile screen as a clear status with a brief explanation and a manual override (manual > auto, so users remain in control). When the user is detected inside, the app can auto-toggle “Available now”, prioritize in-campus announcements, and streamline coordination; when outside, availability is turned off to avoid stale presence. At the same time, the backend aggregates short-lived presence heartbeats (boolean + timestamp, no raw coordinates) into a live on-campus counter shown in the dashboard, giving coordinators immediate situational awareness. The feature is instrumented with non-PII analytics (presence transitions, latency, false-toggle rate by app version) to catch regressions early while respecting privacy.

### c. 1 functionality that is context aware.
The context-aware functionality detects ambient light levels through the device’s light sensor and automatically enables a reading mode when the environment is dim. This adaptation improves visibility and comfort for users interacting with emergency protocols in low-light situations, demonstrating awareness of the user’s physical context and enhancing usability during real-world scenarios such as night shifts or power outages.

<img width="382" height="854" alt="image" src="https://github.com/user-attachments/assets/8923bcf4-b14e-43ac-a0aa-f142bf32d943" />

The image shows the “Protocols & Manuals” screen featuring two key improvements:

Context-aware functionality: a light sensor automatically enables reading mode in low-light conditions for better visibility.

User experience enhancement: a banner informs users that 3 protocols have been updated since their last session, keeping brigadists up to date and reducing errors.


### d. 1 functionality that is considered smart features.
### e. 1 functionality that allows users authentication.

We delivered email/password authentication on Firebase with a UX-first, reactive, and secure design. The UI supports sign up/in/out and password reset with clear validations, localized error messages, loading states, and session persistence that jumps straight to the dashboard. Architecturally, an Observer pattern (FirebaseAuth → AuthClient as Flow/StateFlow → AuthViewModel → AuthGate) drives predictable navigation and clears the back stack on session changes. Security relies on TLS, SDK-managed tokens, re-auth for sensitive actions, and Firestore Rules keyed to request.auth.uid

![WhatsApp Image 2025-10-05 at 7 12 06 AM](https://github.com/user-attachments/assets/394922ee-e598-4153-842f-3506f7c530ce)


### f. 1 functionality that uses external services. (One functionality different form authentication should be connected to the backend)
The reporting feature serves as a strategic integration point for connecting with external services, enabling seamless communication between the application and third-party platforms such as cloud storage and analytics. By abstracting data submission through a repository and use case layer, the app can extend its functionality beyond internal persistence to include secure data synchronization with external APIs, real-time alerting systems.

<img width="382" height="854" alt="image" src="https://github.com/user-attachments/assets/ad0ab6de-042c-44c2-ab88-c2f1a1a1d50a" />


<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
## Ethics Component
Canva link: https://www.canva.com/design/DAG0xxZDojU/T_QCtyKGA-VZhBGdjdhlfg/watch?utm_content=DAG0xxZDojU&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h02b4b7b3b0

Youtube video: https://youtu.be/KTLvv5mo148
<!-- --------------------------------------------------------------------------------------------------------------------------------- -->
