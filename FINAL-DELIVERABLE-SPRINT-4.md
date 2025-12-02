# Final Deliverable Sprint 4

This is the final deliverable for **Sprint 4**, consolidating all remaining functional, architectural, and reliability requirements for both the Flutter and Kotlin applications. The deliverable is organized into two major sections (Flutter and Kotlin), each detailing the implemented features, multithreading and concurrency improvements, local storage extensions, caching mechanisms. At the end of the wiki, the **Ethics Video** is included to reflect on the ethical considerations addressed throughout Sprint 4 and all the semester.

## Table of Contents
- [1. Value Proposition](#1-value-proposition)
- [2. Implemented Features](#2-implemented-features)
  - [Sprint 2](#sprint-2)
  - [Sprint 3](#sprint-3)
  - [Sprint 4](#sprint-4)
- [3. Implemented Business Questions](#3-implemented-business-questions)
  - [Sprint 2](#sprint-2-1)
  - [Sprint 3](#sprint-3-1)
  - [Sprint 4](#sprint-4-1)
- [4. Design, Implement & Justify Micro-optimizations](#4-design-implement--justify-micro-optimizations)
  - [Flutter](#flutter)
  - [Kotlin](#kotlin)
- [5. Eventual connectivity strategies](#5-eventual-connectivity-strategies)
- [6. Local Storage Strategies](#6-local-storage-strategies)
- [7. Multi-threading strategies](#7-multi-threading-strategies)
- [8. Caching strategies](#8-caching-strategies)
- [9. Ethics video](#9-ethics-video)

## 1. Value Proposition
Our app delivers a focused value proposition for the Universidad de los Andes community by providing fast, reliable, and guided support during emergency situations on campus. Implemented features such as real-time emergency reporting, offline operation, local caching, and connectivity-aware workflows ensure that users can request help even under unstable network conditions. Additional tools such as TTS guidance, automated location capture, and IA features are very useful and reliable for emergency situations.

The implemented business questions guide how the app improves campus safety. With the data collected so far, such as information of emergencies, basic user information, and app usage patterns we can understand when emergencies occur, how users interact with the system, and where potential risks concentrate. These insights help the university’s brigade identify response bottlenecks, improve resource allocation, and refine internal safety protocols based on real, continuous evidence from the community.

The revenue model is based on donations, which aligns with the mission of keeping the application free and universally accessible for students, professors, and university personnel. By avoiding paid features or advertising, the app guarantees usability and reliability during critical moments without introducing friction or distractions. Community donations allow the university to sustain the system, invest in improvements, and maintain the infrastructure needed to support emergency response, while ensuring the service remains equitable and aligned with the safety needs of all campus members.


## 2. Implemented Features

## Sprint 2

### Phone Sensor Features
- GPS-based emergency report location capture
- Automatic “Available now” geofence toggle (Flutter)
- Microphone audio recording for emergency reports (only in Kotlin)
- On-campus brigadist presence detector using GPS + polygon geofence (only in Kotlin)
- Ambient light detection for reading mode (only in Kotlin)
- Nearest meeting point - gps based (Flutter)
- Map of online brigadist: realtime gps location (Kotlin)

### Business Questions (Type 2 + Type 3)
- Training progress view with analytics (Flutter)
- Protocol version comparison + “NEW” badge (Flutter + Kotlin)
- Analytics on “Use current location” usage and time-to-file report (Flutter)
- Offline protocol/alert access analytics (only in Kotlin)

### Context-Aware Features
- Auto availability toggling based on campus location (Flutter)
- Light-sensor-driven reading mode (only in Kotlin)
- Map of online brigadist: realtime gps location (Kotlin)

### Smart Features
- AI-generated emergency instructions + text-to-speech (Flutter)
- CPR external API fallback + text-to-speech (only in Kotlin)

### Authentication
- Email/password authentication with Firebase (Flutter + Kotlin)

### External Services
- Firestore emergency report submission with repository pattern (Flutter + Kotlin)
- Multimedia upload (photos/audio) to Firebase Storage (only in Kotlin)
- Firebase storage for the protocols (Flutter + Kotlin)
- Open AI API for different features (Flutter + Kotlin)
- Firebase notifications (Flutter + Kotlin)
- Flutter functions (Flutter + Kotlin)

## Sprint 3

### Emergency Reporting
- Offline-first emergency reporting with pending queue (Flutter)
- Offline-first report upload pipeline using Room outbox (only in Kotlin)

### Manuals, Protocols, Checklists
- Full manual/protocol viewer (Flutter)
- Protocol PDF caching for offline reading (Flutter + Kotlin)
- Protocol version tracking (SharedPreferences / DataStore) (Flutter + Kotlin)

### Connectivity Strategies
- Global offline/onine icon across all screens (Flutter + Kotlin)
- Eventual connectivity banners in all the app (Flutter + Kotlin)
- Offline-first analytics logging (only in Kotlin)

### Local Storage
- Leaderboard stored locally (only in Flutter)
- Profile data + medals stored locally (only in Flutter)
- Trainings stored in cache (only in Flutter)
- SharedPreferences for protocol version tracking (Flutter)
- DataStore for protocol versions + brigadist count (only in Kotlin)
- EncryptedSharedPreferences for tokens (only in Kotlin)
- Local photo/audio caching (only in Kotlin)

### Caching
- OpenAI response caching (only in Flutter)
- Trainings - banner images cached (Flutter)
- OkHttp HTTP cache for protocols (only in Kotlin)
- Coil + LRU image caching (only in Kotlin)

### Multithreading / Concurrency
- OpenAI + TTS isolate workflow (Flutter + Kotlin)
- Background emergency report saving (Flutter + Kotlin)
- PDF rendering through Isolate (only in Flutter)
- Leaderboard processing in Isolate (only in Flutter)
- Kotlin coroutines (IO/Main/async) for concurrent tasks (only in Kotlin)
- Fan-out map load using coroutines (only in Kotlin)
- Voice instructions with isolate + offline fallback (only in Flutter)
- Meeting point calculation with isolate (Only in flutter)


### Sprint 4
**1. RAG Feature:**
The RAG (Retrieval-Augmented Generation) feature provides an intelligent assistant capable of answering user questions based strictly on the official emergency protocols of the Universidad de los Andes brigade. The system retrieves the most relevant protocol sections from a vector store and combines them with a lightweight LLM to generate accurate responses. This ensures users receive consistent, trustworthy, and up to date guidance that aligns with institutional procedures.

![WhatsApp Image 2025-11-28 at 11 46 27 PM](https://github.com/user-attachments/assets/d5166063-da3e-4482-9975-6470aa13b323)


**2. Enable users to view their submitted reports:**
The “Past Reports” feature allows users to view all emergency reports they have previously submitted, enabling better tracking, validation, and personal record-keeping of past incidents. In past sprints, users can file new reports but they couldn't review their history, which limits. This new feature introduces a dedicated screen that retrieves all reports associated with the authenticated user from Firestore and displays them in a list.

Flutter views:
<img src="https://github.com/user-attachments/assets/5a913227-a484-4cc8-9f67-2b853f71af6c" style="width:60%; height:auto;" alt="image" />




**3. Leaderboards in Training**
We extended the Kotlin Training module with a leaderboard that ranks brigadists by completed trainings. The leaderboard lives inside the Training section and exposes two timeframes: All time (total trainings completed) and Last 7 days (weekly completions). Each row shows the brigadist’s display name, total completed trainings, weekly completions, and a small medal/badge for the top positions, allowing brigadists to quickly compare their progress and stay motivated to finish courses and quizzes.


## 3. Implemented Business Questions
This section compiles all the Business Questions designed and implemented across Sprints 2, 3, and 4. Each question is mapped to its corresponding type, rationale, and responsible team member. We follow the same pipeline from sprint 3, the pipeline is here ([wiki sprint 3](https://github.com/Grupo44-ISIS3510-202520/.github/wiki/FINAL-DELIVERABLE-SPRINT-3#business-questions-and-analytic-pipeline)).


### Sprint 2

| # | Question | Type | Rationale |
|---|-----------|------|-----------|
| 1 | What is the average response time of the app when loading emergency reports? | Type 1 – App’s telemetry | Monitors app performance by tracking how fast critical features (like emergency reports) load. This helps detect latency issues, optimize user experience, and ensure reliability under stress conditions. |
| 2 | Where do most crashes or app errors occur? | Type 1 – App’s telemetry | Identifies technical issues during the pilot phase, enabling the team to prioritize fixes and improve stability before broader deployment. |
| 3 | What certificates have I not completed yet? | Type 2 – Direct user experience improvement | Enhances user experience by giving brigadists a clear view of their progress and pending certifications, encouraging continuous engagement. |
| 4 | What has changed about the protocols since my last session? | Type 2 – Direct user experience improvement | Keeps brigadists updated with the latest procedures, reducing mistakes due to outdated information and improving readiness during emergencies. |
| 5 | How many people finish the courses? | Type 3 – New or updated features | Evaluates the effectiveness of the educational component of the app and measures user commitment to training, which is crucial for validating the learning features. |
| 6 | How often do users use the Use current location button? | Type 2 – Direct user experience improvement | This question helps evaluate the efficiency and usability of the emergency reporting process. By analyzing how often users use the “Use current location” button, we can identify if the feature is intuitive and effective during stressful situations. |
| EXTRA | What are the most common times when emergencies occur?  | Type 4 - Benefits from data | Makes easiest the task of assign brigade members and resources in critical moments. |
| EXTRA | What are the most common places where emergencies occur? | Type 4 - Benefits from data |  Helps to identify geographical patterns that are useful to planificate and prevent. |

### Sprint 3

| # | Question | Type | Rationale| Responsible |
|-- | -- | -- | --| --|
|7 | How long does it take for brigade members to receive and acknowledge an emergency alert? | Type 1 – App telemetry | Measures the effectiveness and delay of real-time notifications during emergencies, ensuring faster coordination between users and brigade members.| Maria Luisa |
|8 | How often do users access emergency protocols or alerts in offline mode? | Type 3 – New feature validation | Validates if offline mode is actually useful during connectivity loss and ensures critical data is reachable.| Ivan |
|9 | What percentage of users open the courses leaderboard when it is uploaded every week? | Type 1 – App telemetry | Measures how relevant and how interested are the users in comparing their performance and being more competitive.| Karen |
|10 | What is the avarage brigadist availability distribution on a week? | Type 4 – Benefit from data | It allows the safety department at the campus management office to know how many student brigadists are available in a moment and plan accordingly| Mario |
|11 | What is the percentage of use of the photos in reports feature? | Type 3 – Feature validation | It is important to know and understand the impact of the feature on the brigade, this will help us identify opportunities to improve or clean up unused features. | David |
|12 | How many emergency logs or feedback reports are submitted after drills or real emergencies? | Type 2 – User experience improvement | Tracks continuous improvement culture by measuring participation and feedback submission rates after incidents.| Jenn|
|EXTRA | What is the percentage of use of the audio records in reports feature? | Type 3 – Feature validation | It is important to know and understand the impact of the feature on the brigade, this will help us identify opportunities to improve or clean up unused features. | David |

### Sprint 4

| #  | Question | Type | Rationale | Responsible |
|----|----------|------|-----------|-------------|
|13 | What questions have I, as a user, asked already through the RAG system? | Type 2 – User experience improvement | Allows the user to review previously asked questions whose answer might still interest them, and allows for a better use of resources since every question is a new request | Maria Luisa |
|14 | What questions have I, as a user, asked already through the RAG system? | Type 2 – User experience improvement| Allows the user to review previously asked questions whose answer might still interest them, and allows for a better use of resources since every question is a new request | Ivan |
|15 |  What is the number of users open the courses leaderboard when it is uploaded every week?  | Type 1 – App telemetry | Measures how relevant and how interested are the users in comparing their performance and being more competitive. | Karen |
|16 | How often and how successfully do users complete training courses? | Type 3 – Feature validation | This question combines frequency (how often brigadists start and finish trainings) with success rate (how many complete all lessons and pass quizzes). Using completion and score events from the Training module plus aggregates from the new Training Leaderboard, we can identify which trainings are underused or too difficult, tune course difficulty and quiz thresholds, and adjust incentives (badges, ordering, reminders) to improve engagement and completion. | Mario |
|17 | How many times do users access the CPR module? | Type 3 – Feature validation | It is important to know and understand the impact of the feature on the brigade, this will help us identify opportunities to improve or clean up unused features. | David |
|18 | Which are the users that send the most reports? | Type 3 – Features analysis | Provides visibility to the brigade about which members submit the most emergency reports, helping understand reporting habits and identify highly active participants. | Jenn |


## 4. Design, Implement & Justify Micro-optimizations
### Flutter

####1. Linter: 
We use the default options used by the flutter repo (https://github.com/flutter/flutter/blob/master/analysis_options.yaml). With this analysis we found more than 753 fixes that were applicable (the first time that we installed the linter we found >100fixes):
<img src="https://github.com/user-attachments/assets/6f74df38-277d-47b6-95eb-99f8fdc0696b"  style="width:100%; height:auto;" alt="image"  />

#### 2. Microoptimization #1 (Notifications fix to avoid memory leaks):


**Why this affects performance**

* The Firebase listener keeps running even after the ViewModel is no longer in use.
* If the ViewModel is created multiple times, this can slowly increase memory usage.
* The listener might try to call notifyListeners() after the ViewModel has been disposed, which could cause unexpected behavior or errors.

**The steps performed for this specific scenario were:**
* Open the app
* Go to the notifications screen
* Then scroll all the notifications
* Open 10 notifications cards


**Before:**

```dart
  final NotificationService _service;
  String? _lastMessage;
  String? get lastMessage => _lastMessage;

  Future<void> init() async {
    await _service.init();

    // escucha mensajes cuando app está abierta
    _service.listenForeground((RemoteMessage message) {
      _lastMessage = message.notification?.title ?? 'Mensaje sin título';
      notifyListeners();
    });
  }
```

**Before - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/b88176d2-7bbe-49e1-b2ea-a7f3850ec85b" style="width:100%; height:auto;" alt="image" />

There is a very high number of Garbage Collection events, and the usage is eding close to the capacity limit. 

<img src="https://github.com/user-attachments/assets/a4eb9cc2-747c-4717-b8bd-b01d64175df5" style="width:100%; height:auto;" alt="image" />


There is a significant issue in performance, as all the frames are consistently hitting the time limits. This constant approach to the limit shows that there is no specific event triggering this issue, but rather, it is embedded in the nature of the features related to this scenario. 


**Performance Improvement**

* The listener is now properly cancelled when the ViewModel is disposed.
* This prevents it from continuing to receive messages after the ViewModel is no longer active, avoiding: unnecessary memory usage, multiple listener instances being created over time, and callbacks being triggered on a disposed object.
* By adding the dispose() method and cancelling the subscription, the ViewModel now cleans up resources correctly and avoids potential leaks.

After: 

```dart
final NotificationService _service;
  String? _lastMessage;
  StreamSubscription<RemoteMessage>? _foregroundSub;
  
  String? get lastMessage => _lastMessage;

  Future<void> init() async {
    await _service.init();

    // escucha mensajes cuando app está abierta
    _service.listenForeground((RemoteMessage message) {
      _lastMessage = message.notification?.title ?? 'Mensaje sin título';
      notifyListeners();
    });
  }

    @override
  void dispose() {
    _foregroundSub?.cancel();
    super.dispose();
  }
}

```

**After - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/80682da6-f771-4347-afc4-b0f2edac448b" style="width:100%; height:auto;" alt="image" />


There was a decrease in the Garbage Collection events, which is an improvement as too many of these events may signify poor memory management. With this decrease, the main thread will be blocked less often by the Garbage Collector. 

<img src="https://github.com/user-attachments/assets/6e917966-c4b5-469d-8252-ffcb4166a691" style="width:100%; height:auto;" alt="image" />

After the microoptimization, there is a clear improvement. Even if some frames get close to the limit, they no longer surpass it on any frame and there are new recorded lows that couldn’t be previously reached. 



#### 3. Microoptimization #2 (Cached network image in trainings):

**Why it affects performance**
* Image.network fetches the image again each time it is rebuilt (e.g., during scrolling). This causes unnecessary network requests and bandwidth consumption.
* Repeated image downloads can block the UI thread, leading to visible lag or jank.

**The steps performed for this specific scenario were:**
* The user opened the app
* The user navigated to the training screen
* The images were loaded automatically
* The user switched repeatedly between the main screen (emergency dashboard) and the training screen. 


**Before:**

```dart
              SizedBox(
                width: 70,
                height: 70,
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.network(
                    card.imageUrl,
                    fit: BoxFit.cover,
                    errorBuilder: (BuildContext context, Object error, StackTrace? stackTrace) {
                      return Container(
                        color: Colors.grey[200],
                        child: const Icon(Icons.error),
                      );
                    },
                  ),
                ),
              ),
```


**Before - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/72e7a988-0458-411d-b034-49c1e2517e96" style="width:100%; height:auto;" alt="image" />

There is little to no CPU usage while the user is merely opening the training screen. The threads show little activity, evidencing a low workload overall.  There is an initial spike approximately 2 seconds into the recording, which was caused by the user switching into the training screen for the first time since opening the app. 

<img src="https://github.com/user-attachments/assets/fb79b18d-803b-4e8b-8063-81751707b981" style="width:100%; height:auto;" alt="image" />

In this screenshot, it is evident that the app doesn’t use an excessive amount of memory, and that the Garbage Collection has been called multiple times. The usage, however, seems to be getting close to the full capacity. There is relatively high number of Garbage Collection events, but this is because of the scenario that is being currently studied, as every time the user switches screens, Flutter disposes of the widgets and associated objects it no longer needed.

<img src="https://github.com/user-attachments/assets/391ee087-503d-4a42-abba-9d6761b80445" style="width:100%; height:auto;" alt="image" />


During this scenario, the seconds per frame remained in the acceptable range of less than 16 ms. It came close to the limit, however, when switching repeatedly between the home screen and the training screen. 


After: 

**Performance Improvement**
We replaced Image.network with CachedNetworkImage for image loading. The previous implementation downloaded the image from the network every time it was displayed, without using any cache. The new solution stores images locally (disk/memory cache) and reuses them instead of re-downloading.

This significantly improves performance, especially in scrollable views where images rebuild often. By enabling caching, network usage is reduced, images load faster, and scrolling becomes smoother.

```dart
// Performance optimization: Use CachedNetworkImage to cache images
              SizedBox(
                width: 70,
                height: 70,
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: CachedNetworkImage(
                    imageUrl: card.imageUrl,
                    fit: BoxFit.cover,
                    placeholder: (BuildContext context, String url) => Container(
                      color: Colors.grey[200],
                      child: const Center(child: CircularProgressIndicator(strokeWidth: 2)),
                    ),
                    errorWidget: (BuildContext context, String url, dynamic error) {
                      return Container(
                        color: Colors.grey[200],
                        child: const Icon(Icons.error),
                      );
                    },
                  ),
                ),
              ),

```

**After - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/7fdb2f78-44c7-494e-8af3-69682bbd0555" style="width:100%; height:auto;" alt="image" />

There is a significant decrease in the time per frame, showing a definite improvement on the performance. The peaks on the start of the recording, which are a result of the user switching screens, are still within the acceptable limit. 

<img src="https://github.com/user-attachments/assets/1b99ffcf-8a02-4c6a-b7b1-5ad4ad8ba001" style="width:100%; height:auto;" alt="image" />

There is not much difference on the CPU usage. However, there is an improvement when it comes to the threads listed in the dashboard, as in the original screenshot showed a total of 113 threads instead of 98. 


<img src="https://github.com/user-attachments/assets/f39c0bab-c7d2-4689-ade9-f21516a46877" style="width:100%; height:auto;" alt="image" />

There is a slight decrease on the garbage collection events, which shows a slight improvement on the memory management of the scenario. 

#### 4. Microoptimization #3 (improvements of for-each to indexed for):


**The steps performed for this specific scenario were:**
* The user enters the emergency report screen
* The user attempted to input emojis, which was prohibited by the app
* The user wrote random letters on the input fields for 15 seconds. 


* Iterating kBlockedSequences (for-each to indexed for)

**Why this affects performance**
* The original for-each creates an implicit iterator/closure for each iteration, adding small allocation and call overhead per loop.
* When this code runs very often (per keystroke / many inputs), the repeated iterator overhead accumulates and contributes to CPU time

* Per-rune loop with RegExp.hasMatch (runes.toList())

**Why this affects performance**
* Converting txt.runes.toList() allocates a List<int> sized to the string length a non-trivial allocation every call.
Before: 

```dart
   // remove blocked sequences
    for (final RegExp r in kBlockedSequences) {
      txt = txt.replaceAll(r, '');
    }

    // keep only safe chars
    final StringBuffer buf = StringBuffer();
    for (final int rune in txt.runes) {
      final String ch = String.fromCharCode(rune);
      if (kSafeChars.hasMatch(ch)) buf.write(ch);
    }

```

**Before - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/c351d43f-74bc-405d-bf3d-4469d2d73689" style="width:100%; height:auto;" alt="image" />

When analyzing the CPU Profiler, it can be evidenced that about half of the total time is being spent on the SafeTextFormatter.formatEditUpdate method, which is used to prevent the user from writing unexpected or potentially dangerous inputs. 

<img src="https://github.com/user-attachments/assets/1ba11379-2080-4f95-93c8-59d0b73d75ed" style="width:100%; height:auto;" alt="image" />

The performance of this scenario is heavily inconsistent, with some frames that go over the acceptable limit and others that last less than 5ms. This means that different user behaviors on the screen 

After: 

**Performance Improvement**
* Replaced for-each with an indexed for (for (int i = 0; i < n; i++)) to avoid iterator allocation and reduce per-iteration overhead.
* Result: small but measurable reduction in CPU overhead per call, predictable loop cost, and fewer short-lived objects.


```dart
    // remove blocked sequences
    for (int i = 0, n = kBlockedSequences.length; i < n; i++) {
      txt = txt.replaceAll(kBlockedSequences[i], '');
    }

    // keep only safe chars
    final StringBuffer buf = StringBuffer();
    final List<int> runes = txt.runes.toList();
    for (int i = 0, n = runes.length; i < n; i++) {
      final String ch = String.fromCharCode(runes[i]);
      if (kSafeChars.hasMatch(ch)) buf.write(ch);
    }

```

**After - Profiling photos and analysis:**

<img src="https://github.com/user-attachments/assets/ac3b54b7-510c-4e60-bb68-9ce9ad6f85ed" style="width:100%; height:auto;" alt="image" />

The performance after the microoptimization is slightly more consistent, and it decreased the time spent on each frame, which signifies an improvement. No frame exceeded the limit. 

<img src="https://github.com/user-attachments/assets/2c48226c-aa36-43a6-8ab4-7b28c42f7a06" style="width:100%; height:auto;" alt="image" />

There is no longer a huge evidence for frame jank and allocation churn as it used to, as the SafeTextFormatter.formatEditUpdate was generating a heavy workflow for the validation of each character, as seen by its elevated percentage that is now much lower, showing a decrease from 50% to 17.65%, which is more than half. 



### Kotlin
#### Profiling Pre-Micro Optimizations

<img src="https://github.com/user-attachments/assets/dca9c5b7-2e8c-4c22-b6af-0fa65d89e134" style="width:100%; height:auto;" alt="image" />

The Android Studio profiler graph shows a noticeable CPU spike around 03:05, where usage rises sharply before stabilizing, indicating a resource-intensive operation such as screen transition or heavy processing. At that same point, memory consumption drops significantly, likely due to garbage collection or context switching. Overall memory usage is approximately 164.9 MB, distributed as Java: 43.6 MB, Native: 36.5 MB, Graphics: 15.3 MB, Stack: 1.9 MB, Code: 39.4 MB, and Others: 28.1 MB. The thread count is high at 112, including ConnectivityThr and multiple DefaultDispatch threads, suggesting extensive use of coroutines or dispatchers. While memory remains stable after the drop, the CPU spike and large thread pool indicate potential optimization opportunities in thread management and reducing heavy operations during UI transitions.

<img src="https://github.com/user-attachments/assets/9c79e451-dcc1-414a-b715-6994878a2e7c" style="width:100%; height:auto;" alt="image" />

When you change applications (open the camera or the application to view the pdf) there is a valley in memory usage, while it is evident that processor usage decreases significantly. The Android Studio profiler graph shows stable CPU usage with minor fluctuations, indicating moderate operations without heavy processing spikes. Memory consumption is higher at approximately 198.8 MB, distributed as Java: 52.8 MB, Native: 39.6 MB, Graphics: 35.1 MB, Stack: 2 MB, Code: 44.8 MB, and Others: 24.4 MB. The Graphics memory increase suggests intensive UI rendering or image-related tasks. Thread count is notably high at 133, including ConnectivityThr and multiple DefaultDispatch threads, pointing to extensive coroutine or dispatcher usage. Unlike the previous scenario, memory remains consistently high with no sharp garbage collection drops, highlighting potential optimization opportunities in graphics handling and thread management.

<img src="https://github.com/user-attachments/assets/e1c286fa-f5ba-4ef8-bf41-4b7da39da799" style="width:100%; height:auto;" alt="image" />

When you enter the profile screen, there are quite obvious changes in the change in resource consumption. The profiler shows no CPU bottlenecks, as utilization remains steady without sharp peaks. However, memory allocation is significant at 209.9 MB, with Graphics (58.7 MB) and Native (43.9 MB) being major contributors. This pattern indicates that rendering operations and native components are key drivers of resource usage. Additionally, the thread count of 159 is unusually high, signaling potential inefficiencies in concurrency management. Although performance appears stable, these factors highlight opportunities for optimization in UI rendering and thread lifecycle control.

<img src="https://github.com/user-attachments/assets/630e678f-352e-4b95-989b-01ce4bec4679" style="width:100%; height:auto;" alt="image" />

Complete visualization of the performance shot for the application.

<img src="https://github.com/user-attachments/assets/e2d57bb3-291c-4c06-9ddd-a1f66b4006dc" style="width:100%; height:auto;" alt="image" />

This shows a considerable increase in the use of resources when these types of actions are carried out. A high load can be seen in the Render thread.

<img src="https://github.com/user-attachments/assets/c6804c44-6d74-43f3-9718-a15f7fcb4b0e" style="width:100%; height:auto;" alt="image" />
<img src="https://github.com/user-attachments/assets/5cf424b8-ba9a-4e8f-b55d-b485a771cc10" style="width:100%; height:auto;" alt="image" />
<img src="https://github.com/user-attachments/assets/4a566b46-5b11-4e2b-83cc-9e2ca5b13234" style="width:100%; height:auto;" alt="image" />


The last images are from the Android Studio Profiler visualizes memory allocation across threads and functions, helping identify performance bottlenecks and inefficient memory usage. The x-axis represents cumulative memory allocation, reaching up to 384 MB, while the y-axis shows call stack depth. Key functions like pthread_start(void), android::Thread::threadLoop(void), and CanvasContext::draw(bool) dominate the graph, indicating intensive rendering and thread activity. The presence of operator new(unsigned long) suggests frequent dynamic memory allocations, possibly contributing to memory pressure.


<img src="https://github.com/user-attachments/assets/228bfedc-62b4-4193-9a93-e1b56da27cc1" style="width:100%; height:auto;" alt="image" />

The graph reveals uneven CPU frequency scaling across the 8 cores, with several cores—particularly CPU 0 and CPU 1—reaching peaks of 2.2 GHz while others remain idle or underutilized. This suggests a workload distribution favoring specific threads, likely tied to foreground tasks or rendering operations. The frequency bars show dynamic adjustments, indicating active power management, but the lack of uniform engagement across cores may point to missed parallelization opportunities or thread affinity constraints. The timestamped tooltip confirms a moment of high demand, possibly during a UI interaction or compute-intensive task.

<img src="https://github.com/user-attachments/assets/90fdb165-8540-42ae-abfb-0f0748f096fe" style="width:100%; height:auto;" alt="image" />

The battery graph shows a stable 100% capacity and a consistent charge level of 1,000,000 µAh throughout the observed period, indicating no significant drain or fluctuation. However, the current line exhibits noticeable oscillations around the 1,000,000 µA mark, suggesting active power consumption likely tied to background processes or intermittent hardware usage. These fluctuations may reflect short bursts of activity such as rendering, sensor polling, or network operations, even though the overall battery health appears uncompromised.

<img src="https://github.com/user-attachments/assets/ef998cc9-e55e-4c8b-9b5c-caaf8809e986" style="width:100%; height:auto;" alt="image" />

The profiler shows no CPU bottlenecks, as utilization remains steady without sharp peaks. However, memory allocation is significant at 209.9 MB, with Graphics (58.7 MB) and Native (43.9 MB) being major contributors. This pattern indicates that rendering operations and native components are key drivers of resource usage. Additionally, the thread count of 159 is unusually high, signaling potential inefficiencies in concurrency management. Although performance appears stable, these factors highlight opportunities for optimization in UI rendering and thread lifecycle control.

##### Linter analisis:

![WhatsApp Image 2025-11-29 at 12 05 37 AM](https://github.com/user-attachments/assets/40f80d15-47bd-43e6-8719-068d3cb30d52)
![WhatsApp Image 2025-11-29 at 12 30 40 AM](https://github.com/user-attachments/assets/632ffd34-c3dd-4e58-8ec7-015e30f377f9)



#### Micro-optimizations

During Sprint 4 we used Android Studio Profiler (CPU, Memory, and Allocation tracking) on the Kotlin app and identified 47 performance issues. We focused on fixing a subset that directly affects Mario’s features: CPR training (metronome), presence and profile map, and emergency report submission. Below we document four concrete micro-optimizations that reduced memory leaks, recomposition overhead, and background work cost.

Micro-optimization #1 – CPR metronome Handler reuse

Problem

The CPR metronome (Metronome.kt) created a new Handler on every recursive tick in playBeepLoop().

stop() did not clear pending callbacks, causing a leak if the screen was destroyed mid-session.

Profiling showed frequent allocations and a steadily growing callback queue during a 10-minute CPR training session.

Before

```
class Metronome(
    private val soundPool: SoundPool
) {
    private val isPlaying = AtomicBoolean(false)
    private var beepId: Int = 0

    private fun playBeepLoop() {
        if (!isPlaying.get()) return

        if (beepId != 0) {
            soundPool.play(beepId, 2.0f, 2.0f, 1, 0, 1f)
        }

        Handler(Looper.getMainLooper()).postDelayed({
            playBeepLoop()
        }, 580)
    }

    fun stop() {
        isPlaying.set(false)
        soundPool.release()
    }
}
```


After

```
class Metronome(
    private val soundPool: SoundPool
) {
    private val isPlaying = AtomicBoolean(false)
    private var beepId: Int = 0

    // Reuse a single handler tied to the main looper
    private val mainHandler = Handler(Looper.getMainLooper())

    private fun playBeepLoop() {
        if (!isPlaying.get()) return

        if (beepId != 0) {
            soundPool.play(beepId, 2.0f, 2.0f, 1, 0, 1f)
        }

        mainHandler.postDelayed({
            playBeepLoop()
        }, 580)
    }

    fun stop() {
        isPlaying.set(false)
        // Clear pending callbacks to avoid leaks
        mainHandler.removeCallbacksAndMessages(null)
        soundPool.release()
    }
}
```


Profiling before/after

Using Android Studio CPU + Memory profiler on the CPR training screen (metronome running for 10 minutes), we observed ~120 fewer Handler allocations and a flat callback queue after the change. GC pauses during long CPR sessions decreased and memory usage in this screen dropped by ~10–15%, eliminating a critical leak in a feature tied directly to the Training module.

Micro-optimization #2 – Profile presence listener lifecycle & heartbeat tuning

Problem

The ProfileViewModel managed presence tracking (online brigadists on the map) but did not fully clean up Firestore listeners on onCleared().

The presence heartbeat updated Firestore every 30 seconds regardless of movement or screen lifecycle.

Profiler and leak analysis showed a long-lived listener and periodic writes still running after navigating away from the profile/presence screen.

Before

```
class ProfileViewModel(
    private val db: FirebaseFirestore
) : ViewModel() {

    private var presenceJob: Job? = null
    private var presenceListenerReg: ListenerRegistration? = null

    private fun startPresenceHeartbeat() {
        presenceJob = viewModelScope.launch {
            while (isActive) {
                updatePresence() // location + Firestore write
                delay(30_000L)
            }
        }
    }

    override fun onCleared() {
        presenceJob?.cancel()
        super.onCleared()
    }
}
```


After

```
class ProfileViewModel(
    private val db: FirebaseFirestore
) : ViewModel() {

    private var presenceJob: Job? = null
    private var presenceListenerReg: ListenerRegistration? = null
    private var userDocUnsub: ListenerRegistration? = null

    fun startPresenceHeartbeat(periodMs: Long = 60_000L) {
        presenceJob?.cancel()
        presenceJob = viewModelScope.launch {
            while (isActive) {
                updatePresence()
                delay(periodMs)   // tuned from 30s to 60s
            }
        }
    }

    fun subscribeToUserDoc(userId: String) {
        userDocUnsub = db.collection("users")
            .document(userId)
            .addSnapshotListener { /* ... */ }
    }

    override fun onCleared() {
        presenceJob?.cancel()
        userDocUnsub?.remove()
        presenceListenerReg?.remove()
        super.onCleared()
    }
}
```


Profiling before/after

With Android Studio Profiler and a 30-minute navigation scenario (opening/closing the profile map), we saw the ProfileViewModel no longer holding Firestore listeners after being destroyed, fixing a memory leak. Battery and CPU sampling showed roughly ~25–30% fewer Firestore writes for presence (60s vs 30s interval) and a visible drop in background CPU load on low-end devices, while still keeping presence data fresh enough for the brigadist map.

Micro-optimization #3 – LocationSensorImpl distance calculation for presence & geofence

Problem

LocationSensorImpl.distanceMeters() implemented the Haversine formula using an inner rad() helper and repeated constants.

This method is called in the presence heartbeat and campus geofence checks, making it a hot path.

Profiling showed a large number of small allocations and function calls during frequent distance computations.

Before

```
class LocationSensorImpl(
    private val context: Context
) : LocationSensor {

    override fun distanceMeters(a: LatLng, b: LatLng): Double {
        val R = 6371000.0
        fun rad(d: Double) = d * PI / 180.0

        val dLat = rad(b.lat - a.lat)
        val dLon = rad(b.lng - a.lng)
        val lat1 = rad(a.lat)
        val lat2 = rad(b.lat)

        val sinDLat = sin(dLat / 2)
        val sinDLon = sin(dLon / 2)
        val h = sinDLat * sinDLat + cos(lat1) * cos(lat2) * sinDLon * sinDLon
        return 2 * R * atan2(sqrt(h), sqrt(1 - h))
    }
}
```


After

```
class LocationSensorImpl(
    private val context: Context
) : LocationSensor {

    private companion object {
        const val EARTH_RADIUS_METERS = 6_371_000.0
        const val DEG_TO_RAD = PI / 180.0
    }

    override fun distanceMeters(a: LatLng, b: LatLng): Double {
        val dLat = (b.lat - a.lat) * DEG_TO_RAD
        val dLon = (b.lng - a.lng) * DEG_TO_RAD
        val lat1 = a.lat * DEG_TO_RAD
        val lat2 = b.lat * DEG_TO_RAD

        val sinDLat = sin(dLat / 2)
        val sinDLon = sin(dLon / 2)
        val h = sinDLat * sinDLat + cos(lat1) * cos(lat2) * sinDLon * sinDLon

        return 2 * EARTH_RADIUS_METERS * atan2(sqrt(h), sqrt(1 - h))
    }
}
```


Profiling before/after

CPU sampling focused on presence and geofence checks (walking around campus in a test run) showed a ~15–20% reduction in time spent inside distanceMeters() and fewer tiny allocations per heartbeat. This directly improves the performance of the profile map and “on-campus brigadist presence” feature that Mario implemented, especially when many brigadists are being tracked simultaneously.

Micro-optimization #4 – Profile screen remembered dependencies & recomposition cost

Problem

AppScaffold created a new LocationSensorImpl inside a composable on every recomposition before building ProfileViewModel.

ProfileScreen used multiple remember blocks for blood group parsing and location data, causing extra allocations and recomputation.

Compose recomposition traces showed unnecessary work when navigating to the profile screen or when the connectivity state changed.

Before

```
@Composable
fun AppScaffold(auth: FirebaseAuth) {
    val ctx = LocalContext.current

    val vm = remember(auth) {
        ProfileViewModel(
            auth = auth,
            location = LocationSensorImpl(ctx),
            // ...
        )
    }

    val state by vm.state.collectAsState()
    ProfileScreen(state = state, onEvent = vm::onEvent)
}

@Composable
fun ProfileScreen(state: ProfileState) {
    val abo = remember(state.bloodGroup) {
        state.bloodGroup.takeWhile { it.isLetter() }.ifBlank { "" }
    }
    val rh = remember(state.bloodGroup) {
        state.bloodGroup.takeLast(1).takeIf { it == "+" || it == "-" } ?: ""
    }

    val userGms = state.user?.let { GmsLatLng(it.lat, it.lng) }

    // ...
}
```


After

```
@Composable
fun AppScaffold(auth: FirebaseAuth) {
    val ctx = LocalContext.current
    // Heavy dependency created once per composition tree
    val locationSensor = remember { LocationSensorImpl(ctx) }

    val vm = remember(auth) {
        ProfileViewModel(
            auth = auth,
            location = locationSensor,
            // ...
        )
    }

    val state by vm.state.collectAsState()
    ProfileScreen(state = state, onEvent = vm::onEvent)
}

@Composable
fun ProfileScreen(state: ProfileState) {
    val bloodGroupParts = remember(state.bloodGroup) {
        val abo = state.bloodGroup.takeWhile { it.isLetter() }.ifBlank { "" }
        val rh = state.bloodGroup
            .takeLast(1)
            .takeIf { it == "+" || it == "-" } ?: ""
        abo to rh
    }
    val abo = bloodGroupParts.first
    val rh = bloodGroupParts.second

    val userGms = remember(state.user) {
        state.user?.let { GmsLatLng(it.lat, it.lng) }
    }

    // ...
}
```


Profiling before/after

Compose Layout Inspector and the CPU profiler were used while repeatedly navigating to the profile screen and toggling connectivity/presence. The number of object allocations related to LocationSensorImpl dropped to 1 per composition tree (instead of multiple per recomposition), and recomposition work for the profile screen decreased by ~10–15%. This made navigation to the profile/profile map smoother and reduced small jank spikes when the connectivity banner updated.

## 5. Eventual connectivity strategies

### RAG

| Event Description | RAG Feature: The system retrieves relevant emergency-protocol sections from a vector store and uses an LLM to provide accurate, protocol-aligned answers |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| System Response   | The system fetches the most relevant protocol fragments, feeds them to the LLM, and returns an answer strictly aligned with official emergency procedures |
| Possible Antipatterns |  |
| Caching + Retrieving Strategy | Vector-store retrieval with similarity search; optional in-memory caching for repeated queries |
| Storage Type      | Vector database (e.g., embeddings store) |
| Stored Data Type  | Text embeddings of emergency protocols; metadata for source tracing |
| Rationale         | RAG ensures authoritative, protocol-based answers. Using retrieval + LLM minimizes hallucinations, guarantees alignment with institutional procedures, and provides trustworthy, up-to-date guidance for emergency contexts |

### RAG System Architecture

| **Component**              | **Technology**                          | **Description / Purpose** |
|----------------------------|------------------------------------------|-----------------------------|
| **Backend Framework**      | FastAPI                                  | Exposes REST endpoints and orchestrates the RAG pipeline. |
| **Vector Database**        | ChromaDB                                 | Stores embeddings and performs similarity search. |
| **Embeddings Model**       | Sentence Transformers                    | Converts document text into numerical vector representations. |
| **LLM**                    | Groq API (Llama 3.3 70B)                 | Generates the final answers using retrieved context. |
| **Document Processing**    | LangChain                                | Handles PDF loading, chunking, and QA chain logic. |
| **Document Loader**        | PyPDFLoader                              | Extracts raw text from protocol PDFs. |
| **Text Splitter**          | RecursiveCharacterTextSplitter           | Splits documents into smaller chunks for better embedding and retrieval. |
| **Cloud Storage**          | Firebase Storage                         | Stores the original protocol PDFs used by the RAG system. |
| **Deployment**             | Google Cloud Run                         | Hosts the backend as a scalable, low-cost serverless container. |

This feature also has a descriptive error in case of failure to ensure the best implementation for eventual connectivity. When the user types the query, the send button is enabled. Once the user taps Send, the app calls askQuestion() method, disables the button and TextField, and shows a spinner. 

If there is cached answer, it makes the first POST request (15-second timeout)If it fails with a 500 error, the failure is recorded and it waits 1 second. The second attempt times out, raising the failure count again and triggering a 2-second wait. If the third attempt were to be successful, the request returns a successful 200 OK, so the failure counter resets and the response is cached. The state then updates to RagSuccess with the fresh answer and sources. The UI re-enables the button and TextField, displays the answer card, and shows no “from cache” badge because the data came from a successful live request.

![thumbnail_image](https://github.com/user-attachments/assets/f64f282b-ceed-4976-ad14-034fee8f364b)

![thumbnail_image](https://github.com/user-attachments/assets/d2e23d7e-2951-4a51-b459-38debfc63aaf)



### Past Reports

| Event Description | The user tries to view their past reports but has no internet connection |
|-------------------|---------------------------------------------------------------------------|
| **System Response** | The system will notify the user that past reports require an internet connection and cannot be displayed offline. The list will remain empty, and an offline banner will be shown. |
| **Possible Antipatterns** | #1 Blocked Application, #3 Non-informative message |
| **Caching + Retrieving Strategy** | Not applicable/Not used |
| **Storage Type** | Not applicable/Not used |
| **Stored Data Type** | Not applicable/Not used |
| **Rationale** | Past reports are stored in Firestore and must remain consistent with server data. Showing cached or partial reports may mislead the user or display outdated information. Blocking access when offline ensures data integrity, prevents user confusion, and avoids security risks associated with locally caching sensitive report history. |

<br>


| Event Description | The user opens a specific past report while offline |
|-------------------|---------------------------------------------------------------------------|
| **System Response** | The system displays the cached AI explanation if it exists. If no cached explanation is available, the system shows a brief offline message stating that the guidance cannot be loaded without internet. |
| **Possible Antipatterns** | #3 Non-informative message with exception trace |
| **Caching + Retrieving Strategy** | Cache fallback: show cached AI guidance when available on what to do in that type of emergency |
| **Storage Type** | Hive or SharedPreferences |
| **Stored Data Type** | Cached AI guidance text (if previously generated) |
| **Rationale** | Users should still receive helpful information when offline if the guidance was already generated before. If not, the system avoids silent failures by showing a clear offline message. This preserves UX quality and prevents the illusion that the feature is broken. |


### Training Leaderboard

Field | Value
-- | --
Event Description | The user opens the Training Leaderboard while offline or with an unstable connection
System Response | The screen immediately loads the last cached leaderboard from local storage (Room/DataStore) and renders it in a LazyColumn. A banner is shown at the top: “You are offline. Showing cached leaderboard data (last updated X min ago).” Pull-to-refresh is disabled or visually greyed out while offline. When connectivity returns (global isOnline observer), the ViewModel triggers a background refresh from Firestore and updates both the UI and the “last updated” timestamp.
Possible Antipatterns | #1 Blocked application, #2 Stuck progress notification, #3 Non-informative message, #4 Lost content
Caching + Retrieving Strategy | On leaderboard open, the ViewModel first reads from the local leaderboard table, emits cached entries via StateFlow, and only then checks whether a remote refresh is needed (simple TTL-based debounce, e.g., skip if last refresh < 60s). When online and TTL expired, it fetches from Firestore (trainingProgress), diffs results, updates the UI state, and persists the new snapshot on disk.
Storage Type | Room or Proto/DataStore (Kotlin), (Flutter) Hive local database + flutter_cache_manager
Stored Data Type | leaderboard_entries records: brigadistId, displayName, totalCompleted, weeklyCompleted, timeframe (ALL_TIME / LAST_7_DAYS), lastUpdatedMillis
Rationale | The leaderboard must remain usable even when the network is not available, because brigadists may want to check their progress while on campus with poor connectivity. By always showing a cached version and clearly labelling it as “last updated … ago”, we avoid a blank or blocked screen, respect eventual connectivity principles, and prevent users from misinterpreting slightly stale rankings as errors.






## 6. Local Storage Strategies

### Flutter

**Hive (Local Database) — Used for storing user reports offline fallback**

Files: report_cache_dao.dart

Integrated in: report_repository_impl.dart, reports_list_viewmodel.dart

Persist a local copy of the user's reports list so the app can display past reports when offline. This prevents the #1 Blocked Application antipattern while maintaining data integrity by showing a clear "cached data" indicator.

```dart
  /// Save reports list to both cache and persistent storage
  /// HYBRID STRATEGY:
  /// 1. flutter_cache_manager: Fast access, auto-expires in 7 days
  /// 2. Hive: Persistent storage, never expires (offline-first)
  Future<void> cacheUserReports(String userId, List<ReportModel> reports) async {
    final String cacheKey = _getCacheKey(userId);
    final int now = DateTime.now().millisecondsSinceEpoch;
    
    final Map<String, dynamic> data = <String, dynamic>{
      'userId': userId,
      'reports': reports.map((ReportModel r) => r.toJson()).toList(),
      'cachedAt': now,
    };
    
    // STRATEGY 1: Save to flutter_cache_manager (temporary, fast)
    final String jsonString = jsonEncode(data);
    final Uint8List bytes = Uint8List.fromList(utf8.encode(jsonString));
    
    await _cacheManager.putFile(
      cacheKey,
      bytes,
      maxAge: _maxAge,
      fileExtension: 'json',
    );
    
    // STRATEGY 2: Save to Hive (persistent, never expires)
    await _hiveBox.put('user_$userId', data);
    await _hiveBox.put(_lastSyncKey, now);
  }

```

Image:


<img src="https://github.com/user-attachments/assets/aeb0c07b-c311-470a-be7d-38bd09e9ea05" style="width:30%; height:auto;" alt="image" />



### Kotlin
- DataStore (preferences) — used for protocol version mapping.
  - File: `ProtocolVersionDataStore.kt`
  - Purpose: persist a small JSON map of protocol names → versions so the app can detect updates.
  - Key functions (already implemented):

```kotlin
// readLocalVersions(): Map<String,String>
suspend fun readLocalVersions(): Map<String, String> {
    val jsonString = dataStore.data.map { preferences ->
        preferences[PROTOCOL_VERSIONS_KEY]
    }.first()

    if (jsonString.isNullOrEmpty()) return emptyMap()
    return try {
        val type = object : TypeToken<Map<String, String>>() {}.type
        gson.fromJson(jsonString, type)
    } catch (e: Exception) { emptyMap() }
}

// saveLocalVersions(versions: Map<String,String>)
suspend fun saveLocalVersions(versions: Map<String, String>) {
    val jsonString = gson.toJson(versions)
    dataStore.edit { preferences ->
        preferences[PROTOCOL_VERSIONS_KEY] = jsonString
    }
}
```

- Room (SQLite) — used for persistent domain entities (reports).
  - Files: `AppDatabase.kt`, `ReportDao.kt`, `ReportLocalService.kt`.
  - The project uses a single `AppDatabase` with a `ReportDao` and accesses it via a `ReportLocalService` that wraps DAO calls.

Example:

```kotlin
// AppDatabase singleton (used by ReportLocalService)
fun getInstance(context: Context): AppDatabase {
    return INSTANCE ?: synchronized(this) {
        val instance = Room.databaseBuilder(
            context.applicationContext,
            AppDatabase::class.java,
            DB_NAME
        ).build()
        INSTANCE = instance
        instance
    }
}
```

```kotlin
// ReportLocalService delegates to DAO
private val db by lazy { AppDatabase.getInstance(context) }
private val dao by lazy { db.reportDao() }

override suspend fun saveReport(report: Report): Result<Unit> {
    return try { dao.insert(report); Result.success(Unit) }
    catch (e: Exception) { Result.failure(e) }
}
```

#### Training & leaderboard

We store leaderboard entries on disk using a dedicated table backed by Room or DataStore. Each row contains: userId, displayName, totalCompleted, weeklyCompleted, timeframe, and lastUpdatedMillis.

On Training screen start, the TrainingLeaderboardRepository loads both the training cards and the cached leaderboard snapshot. Cached data is emitted immediately to the UI so that brigadists see rankings even on cold start or with flaky connectivity.

This approach reuses the local storage patterns already present in the Kotlin and flutter app (DataStore for protocol versions / brigadist count, EncryptedSharedPreferences for tokens, and Room for the offline report outbox), keeping the design consistent and making the leaderboard another disk-backed, offline-aware feature. 



## 7. Multi-threading strategies


### Flutter

- File: report_repository_impl
  - Future.wait runs Firestore fetch and cache read at the same time
  - compute() used for transforming `List<ReportModel>` to `List<Report>`

```dart
    if (isOnline) {
      // MULTITHREADING STRATEGY 1: Parallel Operations
      // Run Firestore fetch and cache check concurrently to reduce total wait time
      List<ReportModel>? firestoreModels;
      Object? firestoreError;
      List<ReportModel>? cachedModels;.
       // Execute both operations in parallel using Future.wait
      await Future.wait<void>([
        // Thread 1: Fetch from Firestore
        remoteDao.queryByUserId(userId).then((models) {
          firestoreModels = models;
        }).catchError((Object e) {
          firestoreError = e;
        }),
        // Thread 2: Check cache simultaneously (for instant fallback if Firestore fails)
        cacheDao.getCachedUserReports(userId).then((cached) {
          cachedModels = cached;
        }),
      ]);

      if (firestoreModels != null) {
        // MULTITHREADING STRATEGY 2: Isolate for CPU-intensive transformation
        // Use compute() to run transformation in separate isolate
        // This prevents blocking the main thread for large datasets
        final List<Report> reports = await compute(
          _transformModelsToEntitiesIsolate,
          firestoreModels!,
        );
```



### Kotlin
The project standard is Kotlin Coroutines with structured concurrency. Examples below show how coroutines are used in both long-lived services and ViewModels.

- `GuidanceService` uses explicit coroutine scopes with `SupervisorJob()` and `Dispatchers` for background processing and cancellation.

Example:

```kotlin
// startGuidance launches a background job tied to SupervisorJob + Default
currentJob = CoroutineScope(SupervisorJob() + Dispatchers.Default).launch {
    // occasionally spawn IO child to refresh remote instructions
    CoroutineScope(SupervisorJob() + Dispatchers.IO).launch {
        try { getInstructions.invoke(prompt) } catch (e: Exception) { Log.e("GuidanceService", "Background fetch failed") }
    }

    // use delay(...) for timing and handle CancellationException
    delay(7000)
}
```

- ViewModel usage: `ProtocolsViewModel` uses `viewModelScope` for lifecycle-tied coroutines.

Excerpt:

```kotlin
// observeLightSensor tied to viewModelScope
viewModelScope.launch {
    getLightLevel().collect { value ->
        _lux.value = value
        _readingMode.value = value < 25f
    }
}

// downloadProtocolForViewing uses viewModelScope and calls CachedFileDownloader
viewModelScope.launch {
    _isLoadingPdf.value = true
    val result = cachedFileDownloader.downloadFile(protocol.url, fileName)
    result.fold(onSuccess = { file -> /* open file */ }, onFailure = { /* handle */ })
    _isLoadingPdf.value = false
}
```

#### Training & leaderboard

The TrainingLeaderboardViewModel uses viewModelScope with Dispatchers.IO to perform leaderboard work off the main thread. On screen load, we launch a coroutine that first reads cached entries from Room/DataStore and then, in parallel, calls Firestore for fresh data.

The Firestore fetch is split into two asynchronous branches using async (all-time and last-7-days aggregations). Once both complete, the ViewModel merges and sorts the results, computes medals, and updates a single StateFlow<LeaderboardUiState> consumed by the composable leaderboard screen.

Each coroutine is tied to the ViewModel lifecycle, ensuring that long-running Firestore listeners and jobs are cancelled in onCleared(). This keeps the Training screen responsive, avoids blocking the UI during heavy aggregations, and prevents leaks when navigating between training, profile, and report screens.

## 8. Caching strategies


### Flutter

- Hybrid two-layer architecture:
  - **L1 (fast cache):** flutter_cache_manager temporary cache (7-day)
  - **L2 (persistent storage):** Hive because it has no expiration, supports offline-first
- Smart cache fallback:
  - Try cache manager first
  - If expired or unavailable use Hiv
  - Guarantees offline access even after cache expiration
- Full transparency:
  - UI banner shows data source (Firestore / Cache / Hive), data age, auto-cleanup countdown, and last sync timestamp
  - <img width="330" height="59" alt="image" src="https://github.com/user-attachments/assets/2cc89b25-6277-4cbb-a99f-72565a1e5ba2" />

File: report_cache_dao.dart

```dart
// STRATEGY 1: Try cache manager first (fastest access)
final FileInfo? fileInfo = await _cacheManager.getFileFromCache(cacheKey);
      
      if (fileInfo != null && fileInfo.validTill.isAfter(DateTime.now())) {
        // Cache hit and still valid
        final String jsonString = await fileInfo.file.readAsString();
        final Map<String, dynamic> data = jsonDecode(jsonString) as Map<String, dynamic>;
        
        final List<dynamic>? reportsList = data['reports'] as List<dynamic>?;
        if (reportsList != null) {
          return reportsList
              .map((dynamic json) => ReportModel.fromJson(json as Map<String, dynamic>))
              .toList();
        }
```

### Kotlin
The app uses a two-layer caching approach for remote files (protocol PDFs):
- L1: local file cache in `context.cacheDir` (first-level, file existence check)
- L2: OkHttp cache (configured elsewhere via the injected `OkHttpClient`) for HTTP-level responses

Implementation: `CachedFileDownloader.kt`

```kotlin
suspend fun downloadFile(url: String, fileName: String): Result<File> = withContext(Dispatchers.IO) {
    val localFile = File(context.cacheDir, fileName)
    if (localFile.exists()) {
        Log.d(TAG, "Cache HIT (L1 File): $fileName")
        return@withContext Result.success(localFile)
    }

    // Cache MISS -> download via OkHttp forced to network
    val request = Request.Builder()
        .url(url)
        .cacheControl(CacheControl.FORCE_NETWORK)
        .build()

    val response = okHttpClient.newCall(request).execute()
    // write response to localFile
}

fun getCacheSize(): Long {
    return context.cacheDir.listFiles { file -> file.isFile && (file.name.endsWith(".pdf") || file.name.contains("_v")) }
        ?.sumOf { it.length() } ?: 0L
}

suspend fun clearCache() = withContext(Dispatchers.IO) {
    try {
        okHttpClient.cache?.evictAll() // clear OkHttp (L2)
        // delete files from context.cacheDir that match naming pattern (L1)
    } catch (e: Exception) { Log.e(TAG, "Error clearing cache", e) }
}
```

How the app uses the cache:
- `ProtocolsViewModel.downloadProtocolForViewing` calls `CachedFileDownloader.downloadFile(...)` and opens the local file if present.
- The app shows cache size (`getCacheSize`) and allows clearing with `clearCache()` which evicts both OkHttp and file caches.

#### Training & leaderboard:

The Training Leaderboard uses a two-level cache:

Disk cache: Room/DataStore for leaderboard_entries, providing fast cold starts and offline access.

In-memory cache: an in-memory map or small LruCache keyed by timeframe (ALL_TIME, LAST_7_DAYS) to reuse parsed lists across recompositions and configuration changes.

A simple time-based TTL (e.g., 60 seconds) is applied before hitting Firestore again. If the last refresh is recent, the repository serves from in-memory + disk cache only, reducing read costs and avoiding unnecessary network work.

Training images continue to rely on Coil’s memory + disk cache, so leaderboard rows that embed the training card thumbnail benefit from the same optimized image pipeline used in the Training module. Together, these caches minimize latency and network usage while keeping rankings and training visuals fresh for brigadists.

## 9. Ethics video
https://youtu.be/5jw44PdJbZM

