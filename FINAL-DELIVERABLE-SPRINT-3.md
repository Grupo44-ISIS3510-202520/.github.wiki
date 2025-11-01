# Final deliverable sprint 3

This is the final deliverable for sprint 3. It begins with the **Enhancements from Sprint 2**, which include separate sections for Flutter and Kotlin, detailing the improvements made during the last few weeks. The main focus is on the **Final Deliverable for Sprint 3**, presented in two parts (Flutter and Kotlin) each covering: Implemented Features, Multithreading - concurrency, Local storage, Caching, and Summary of the implemented features. This section also includes the download links for the *firebase links APKs of both versions*. At the end of the wiki, the **video on ethics** is included to reflect on the ethical considerations addressed during sprint 3.


## Table of Contents 
- [Enhacements sprint 2](#Enhacements-sprint-2)
- [Final deliverable sprint 3: Flutter](#1Flutter)
   - [Implemented Features](#Implemented-Features)
   - [Multithreading - concurrency](#Multithreading---concurrency)
   - [Local storage](#Local-storage)
   - [Caching](#Caching)
   - [Summary](#Summary)
- [Final deliverable sprint 3: Kotlin](#2Kotlin)
   - [Implemented Features](#Implemented-Features-1)
   - [Multithreading - concurrency](#Multithreading---concurrency-1)
   - [Local storage](#Local-storage-1)
   - [Caching](#Caching-1)
   - [Summary](#Summary-1)
- [Ethics video](#Ethics-video)
 

# Enhacements sprint 2:

We made the necessary adjustments based on Mario's feedback:
* Adjustments to the architecture
* Change of all BQ and analytic pipeline
* Validations in registration form (no emojis, maximum number of characters)
* Blocking of the Open AI smart feature button
* Portait mode only (DeviceOrientation.portraitUp)

[Enhancements flutter wiki github](https://github.com/Grupo44-ISIS3510-202520/.github/wiki/SPRINT-2%3A-Improvements-flutter)

[Enhancements kotlin wiki github](https://github.com/Grupo44-ISIS3510-202520/.github/wiki/SPRINT-2%3A-Improvements-kotlin)

### Implemented Features sprint 2:
* One tap emergency button: to phone #0000
* Manuals and checklists to do in different cases
* Guides for CPR
* Emergency report
* Smart feature Open AI
* Closest meeting point
* Updated protocols
* Auth - login
* Auth - auth
* Trainings screen
* Profile view
* sensors: gps, autobright
* cas: gps, autobright

# SPRINT 3
## Business questions and analytic pipeline:

The pipeline is explained in the enhacements [wiki sprint 2 enhacements](https://github.com/Grupo44-ISIS3510-202520/.github/wiki/SPRINT-2%3A-Improvements-flutter). The process is to load the data from firestore to bigquery, then is consumed by google spreadsheets.

For this sprint we follow the same pipeline as sprint 2:

```mermaid
flowchart TD

    subgraph A["Firestore (Firebase)"]
        F1["posts_raw_changelog collection"]
        F2["JSON documents with fields:"]
        F1 --> F2
    end

    subgraph B["BigQuery (Data Warehouse)"]
        B1["Dataset: g44-moviles-new.firestore_export"]
        B2["Raw Table: posts_raw_changelog"]
        B3["View: depends on the Firestore collection"]
        B4["Data transformations:
        • Parse JSON fields
        • Convert UTC → America/Bogota
        • Create columns:
          - depends on the Firestore document"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph C["Google Sheets (Dashboard)"]
        C1["Connected via:
        Extensions → BigQuery → Connect to BigQuery"]
        C2["Visual charts:
        • depends on the BQ"]
        C3["Auto refresh: Daily"]
        C1 --> C2 --> C3
    end

    A -->|Daily export| B
    B -->|View auto-updates daily| C
```` 

Some of the questions that were previously done in sprint 2 are:

Type 4: Benefits from data – 1 question
* What are the most common times when emergencies occur? Makes easiest the task of assign brigade members and resources in critical moments.
* What are the most common places where emergencies occur? Helps to identify geographical patterns that are useful to planificate and prevent.

Type 3: New feature validation
* How often do users use the use current location button?

<img width="639" height="799" alt="image" src="https://github.com/user-attachments/assets/7b34595a-a55a-4255-9351-645e51c89194" />
 
For the sprint 3, the questions that we have done are:

### Implemented Business Questions sprint 3

| # | Question | Type | Rationale| Responsible |
|-- | -- | -- | --| --|
|7 | How long does it take for brigade members to receive and acknowledge an emergency alert? | Type 1 – App telemetry | Measures the effectiveness and delay of real-time notifications during emergencies, ensuring faster coordination between users and brigade members.| Maria Luisa |
|8 | How often do users access emergency protocols or alerts in offline mode? | Type 3 – New feature validation | Validates if offline mode is actually useful during connectivity loss and ensures critical data is reachable.| Ivan |
|9 | What percentage of users open the courses leaderboard when it is uploaded every week? | Type 1 – App telemetry | Measures how relevant and how interested are the users in comparing their performance and being more competitive.| Karen |
|10 | What is the avarage brigadist availability distribution on a week? | Type 4 – Benefit from data | It allows the safety department at the campus management office to know how many student brigadists are available in a moment and plan accordingly| Mario |
|11 | How many times do users access the CPR module? | Type 3 – Feature validation | It is important to know and understand the impact of the feature on the brigade, this will help us identify opportunities to improve or clean up unused features. | David |
|12 | How many emergency logs or feedback reports are submitted after drills or real emergencies? | Type 2 – User experience improvement | Tracks continuous improvement culture by measuring participation and feedback submission rates after incidents.| Jenn|


# 1.Flutter
https://appdistribution.firebase.dev/i/b5073ac68d248f10

## Implemented Features
* One tap emergency button
<img width="367" height="276" alt="image" src="https://github.com/user-attachments/assets/5025126f-50f0-47e5-8dee-024700c7430a" />

* Manuals and checklists to do in different cases & Guides and protocols

<img width="362" height="481" alt="image" src="https://github.com/user-attachments/assets/e3a13ef0-7075-4945-977a-caeaf989c34e" />


* Emergency report
<img width="361" height="800" alt="image" src="https://github.com/user-attachments/assets/2995d390-bf41-4cfc-a4d8-3202a81a3cf2" />


* Enhacements for all the previous features

<img width="378" height="410" alt="image" src="https://github.com/user-attachments/assets/d529c659-4b7b-4032-af9b-92223fd88632" />

* Connectivity stategies for emergency report, auth, register, profile, protocols, training, smart feature

-> the banner appears when you are offline in any of the screens

<img width="381" height="347" alt="image" src="https://github.com/user-attachments/assets/9e1489cb-1582-48be-ab1c-85ac3f0e089a" />

* Local storage: leaderboard, protocols, profile
<img width="432" height="235" alt="image" src="https://github.com/user-attachments/assets/bd0557d5-0400-430f-84b4-239198b77de8" />

---

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/2ca49c3b-acd3-4d67-b3bd-f386dcb22663" />


* Caching: open ai responses, emergency reports, leaderboard

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/4af09c5d-1b7b-413e-8414-eef790ec4de4" />



* Multithreading: open ai requests, trainings load

1. when you press the voice instructions an isolate is used:
<img width="438" height="201" alt="image" src="https://github.com/user-attachments/assets/2f93df13-a2ae-428c-97e9-025155d72c5b" />

### Multithreading - concurrency

* **Voice feature using Isolate for OpenAI and TTS**
When the user presses “Voice instructions,” Isolate is used to handle the heavy OpenAI API call and text processing.
``` dart
 final receivePort = ReceivePort();
 final apiKey = dotenv.env['OPENAI_API_KEY'] ?? '';
 final typeName = type.isEmpty ? 'Emergency' : type;

 await Isolate.spawn(
        openAIIsolateEntry,
        OpenAIIsolateMessage(receivePort.sendPort, typeName, apiKey),
      );
```

Isolate.spawn(entry, message) creates a new isolate that executes entry with message. 

We use ReceivePort in the UI to wait for the result: await receivePort.first. When the worker finishes, it performs sendPort.send(text) and then terminates.

* **Emergency report saving (background)**
send emergency reports asynchronously so the user doesn’t wait (with an isolate).

* **PDF rendering will be done through Isolate, to optimize perfrmance and avoid blocking the main thread**

### Local storage
* **Emergency report local saving**
allow offline report submission (it's also related to connectivity).
When the user submits a report:

 - If online, save directly to Firestore and return the generated ID.
 - If offline, save the report locally (Hive box) under a “pending queue”.
 - Later, when the device reconnects, automatically push the pending items to Firestore.

``` dart
class ReportLocalDao {
  static const _box = 'pending_reports';

  Future<void> init() async {
    if (!Hive.isBoxOpen(_box)) {
      await Hive.openBox<Map>(_box);
    }
  }

  Future<void> savePending(ReportModel model) async {
    final box = Hive.box<Map>(_box);
    final key = model.id.toString();
    await box.put(key, {
      'id': model.id,
      ...model.toJson(),
      'createdAtMs': model.createdAtMs,
    });
  }

  Future<List<ReportModel>> listPending() async {
    final box = Hive.box<Map>(_box);
    return box.values
        .map(
          (m) => ReportModel.fromJson(
            Map<String, dynamic>.from(m),
            id: (m['id'] as num).toInt(),
          ),
        )
        .toList();
  }
```
The methods with Hive overall help to:
1.fetch all stored reports from Hive (listPending()).

2. Uploads each one to Firestore via ReportFirestoreDao.set(report).

3. Removes the successfully synced items from Hive.


* **The app uses SharedPreferences to store the last version of the protocol PDFs seen by the user** , so that it may compare the last viewed version with the last version of the PDF in FireStore, so that when the protocols are updated, the user is notfied accordingly through the "NEW" badge. 

* **Profile screen and medals awarded storage to save a new medal locally.**


### Eventual connectivity
* **Offline first emergency reports**

send locally saved reports once network returns.

When the user goes offline, connectivity changes, then the a banner shows: “Hey Uniandino, you’re offline”. In the view whe show the OfflineBanner widget only when vm.offline is true.

``` dart
...
body: Column(
            children: [
              if (vm.offline) const OfflineBanner(),
              Expanded(
                child: SafeArea(
...
```
The offline is changed through the viewmodel (connectivity subscription, and update on changes). It's connected to the functionality of the storage strategy of hive. The banner it's a message with a yellow background:

``` dart
class OfflineBanner extends StatelessWidget {
  final String message;

  const OfflineBanner({
    super.key,
    this.message = "Hey Uniandino, you’re offline! Reconnect to get all features back.",
  });

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.only(bottom: 12),
      child: Card(
        color: Color(0xFFFFF3CD),
        elevation: 0,
        margin: EdgeInsets.zero,
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Text(
            "Hey Uniandino, you’re offline! Reconnect to get all features back.",
            style: TextStyle(color: Color(0xFF856404)),
          ),
        ),
      ),
    );
  }
}
```


* ** Voice fallback:** 
maintain smart voice feedback even without connectivity.

``` dart
    // wait for message from isolate
    final text = await receivePort.first as String;

    // play result
    if (text.startsWith('Error:')) {
      await tts.speak('An error occurred generating the voice instructions.');
    } else {
      await tts.speak(text);
    }
  } catch (e) {
    // fallback if TTS or isolate fails
    try {
      await tts.speak('An unexpected error occurred.');
    } catch (_) {}
  } finally {
    generatingVoice = false;
    notifyListeners();
  }
```

Before spawning, we ask connectivity.isOnline(). If there is no Internet connection, we do not create the isolate. TTS plays the offline message and we exit via finally, ensuring that generatingVoice returns to false.

* **auth retry**
automatically retry login or registration if the network drops during authentication.

* **The protocol PDFs will be available offline through the use of the caching strategy. In case they aren't currently on the app's cache, the app will correctly display a non-conectivity message without causing an error.** 


### Caching

* **Cache last OpenAI response:**
Hive box voice_cache storing { type: string, text: string, timestamp: int }

``` dart
Future<String> getInstructionText({required String emergencyType}) async {
    final box = await Hive.openBox<String>('ai_cache');
    final key = emergencyType.toLowerCase().trim();

    // check cache first
    final cached = box.get(key);
    if (cached != null) {
      return cached;
    }

    if (_apiKey.isEmpty) {
      throw Exception('missing OPENAI_API_KEY');
    }

    final res = await http.post(
      Uri.parse(_endpoint),
      headers: {
        'Authorization': 'Bearer $_apiKey',
        'Content-Type': 'application/json',
      },
      body: jsonEncode({
        'model': _model,
        'temperature': 0.2,
        'messages': [
          {
            'role': 'system',
            'content': 'You are a safety assistant. Give clear, short steps.',
          },
          {
            'role': 'user',
            'content':
                'Give 2-4 numbered steps for emergency: "$emergencyType". Keep it concise.',
          },
        ],
      }),
    );

    if (res.statusCode != 200) {
      throw Exception('OpenAI ${res.statusCode}: ${res.body}');
    }
    final data = json.decode(res.body) as Map<String, dynamic>;

    final text = (data['choices']?[0]?['message']?['content'] ?? '')
        .toString()
        .trim();

    // cache result
    await box.put(
      key,
      jsonEncode({
        'text': text,
        'timestamp': DateTime.now().millisecondsSinceEpoch,
      }),
    );
    return text;
  }
```
The app caches AI-generated voice instructions locally using Hive. If the same emergency type is requested again, the cached version is reused instead of calling the OpenAI API. This reduces network calls, improves performance, and ensures usability during intermittent connectivity (for now we only have a call for a generic emergency in the report emergency). It's also related to eventual connectivity, since there is an automatic resync of Hive and the responses of openai when network returns.

To initiliaze hive we edit the main, to register the local store:
``` dart
await Hive.openBox<String>('ai_cache'); //register box for openai cache
``` 

And we also initilize in the worker of the thread because we are using an isolate. So we also initialize in the openai_isolate.dart

``` dart
Future<void> openAIIsolateEntry(OpenAIIsolateMessage message) async {
    try {
    Hive.init(message.appDocPath);
  } catch ......
``` 

* **The protocol PDFs can be stored on cache, so that they can be viewed, even when there is no conection.**

* **Cache for the trainings info: Hive box storing (id, title, subtitle, progress label and progress %)**

### Summary

| Feature | Category | Person |
|----------|-----------|--------|
| Voice feature using Isolate for OpenAI and TTS | Multithreading - concurrency | Jenn |
| Emergency report saving (background) | Multithreading - concurrency | Jenn |
| PDF rendering through Isolate | Multithreading - concurrency | Maria Luisa |
| Emergency report local saving | Local storage | Jenn |
| Last viewed protocol version stroed in SharedPreferences | Local storage | Maria Luisa |
| Offline first emergency reports | Eventual connectivity | Jenn |
| Voice fallback | Eventual connectivity | Jenn |
| Auth retry | Eventual connectivity | Jenn |
| Protocol PDFs available offline + Fallback | Eventual connectivity | Maria Luisa |
| Cache last OpenAI response | Caching | Jenn |
| Protocol PDFs stored in cache | Caching | Maria Luisa |
| Trainings info (title, description and progress) stored in cache | Caching | Karen |
| Profile and medals stored in local storage | Local storage | Karen |
| Training progress updates when online | Eventual connectivity | Karen |
| cached_network_image for images on the trainings  | Caching| Karen |
| leaderboard updates using Isolate | Multithreading| Karen |
| Avatar profile picture local saving | Local storage | Karen |



***

## 2.Kotlin:
https://appdistribution.firebase.dev/i/b5073ac68d248f10

### Enhacements sprint 2:
#### Versioning for Bussines Question What has changed about the protocols since my last session? - Type 2
### Business questions and analytic pipeline:
#### How often do users access emergency protocols or alerts in offline mode? - Type3
The app uses Offline Event Logging through Firebase Analytics.
When users access Protocols or Alerts, events are recorded even without internet connectivity.
These events —such as protocol_access, alert_access, and connectivity_change— are stored locally and automatically synced when the device reconnects.

```kotlin
object AnalyticsLogger {
  fun logProtocolAccess(id: String, title: String, isOffline: Boolean) {
    val bundle = Bundle().apply {
      putString("protocol_id", id)
      putString("protocol_title", title)
      putBoolean("is_offline", isOffline)
      putLong("timestamp", System.currentTimeMillis())
    }
    Firebase.analytics.logEvent("protocol_access", bundle)
  }

  fun logConnectivityChange(isOnline: Boolean) {
    val bundle = Bundle().apply {
      putBoolean("is_online", isOnline)
      Firebase.analytics.logEvent("connectivity_change", bundle)
    }
  }
}

```

<img width="733" height="340" alt="image" src="https://github.com/user-attachments/assets/8145b9fc-a66f-4510-b853-be51afe5ca67" />

### Multithreading - concurrency: 
In general we will made use of the Concurrence Design Patter fon Android using Kotlin: 
```kotlin
class MyViewModel : ViewModel(){
  fun corutineFun(){
    viewModelScope.launch {
      suspendFun()
      // Modify UI
    }
  }
  
  suspend fun suspendFun() = withContext(Dispatchers.<type>) {
    // <type> can be Main, IO or Default
    ..
  }
}
```

<details>
<summary>Functionalities: </summary>
<ul>
<li>Reports: This feature will use multi-thread to upload the photos and audios of the reports while the user can continue using the app, avoiding to block the main thread. </li>
<li>Calls: This feature will not be using multi-thread. This because it does not exist a reson why to do it, or not will be programmed by us, because actually while the user is making the call the app will be on background, so, it is a way of use multi-thread. </li>
<li>Alerts: </li>
<li>Protocols:This feature uses multi-threading to download and cache protocol files without blocking the main thread. While the user navigates through the app, network and file operations run in the background, improving responsiveness and allowing offline access. The asynchronous execution also handles version checks and cache updates concurrently.  </li>
<li>Courses: </li>
<li>Profile: </li>
<li>CPR: This feature will use multi-threading, so assistance will work even if the user is not on the screen for this service. This is done to avoid possible interactive touches that could stop or affect assistance. </li>
</ul>
</details>




Map ViewModel (IO + Main + async/await)

```kotlin
@HiltViewModel
class MapViewModel @Inject constructor(
  private val campusRepo: CampusRepo,
  private val presenceRepo: PresenceRepo
) : ViewModel() {

  data class MapState(
    val campusPolygon: List<LatLng>? = null,
    val markers: List<MapMarker> = emptyList()
  )
  private val _mapState = MutableStateFlow(MapState())
  val mapState: StateFlow<MapState> = _mapState.asStateFlow()

  fun loadMapData() = viewModelScope.launch {
    try {
      val polygonDef = async(Dispatchers.IO) { campusRepo.loadPolygon() }
      val markersDef = async(Dispatchers.IO) { presenceRepo.loadRecentMarkers() }
      val (polygon, markers) = awaitAll(polygonDef, markersDef)
      _mapState.value = MapState(polygon as List<LatLng>, markers as List<MapMarker>)
    } catch (_: Exception) {
      
    }
  }
}
```



### Local storage
#### Shared Preferences
```kotlin
// Reading
val sharedPref = activity?.getPreferences(Context.MODE_PRIVATE) ?: return
val defaultValue = resources.getInteger(R.integer.saved_high_score_default_key)
val highScore = sharedPref.getInt(getString(R.string.saved_high_score_key), defaultValue)

// Writing
val sharedPref = activity?.getPreferences(Context.MODE_PRIVATE) ?: return
with (sharedPref.edit()) {
    putInt(getString(R.string.saved_high_score_key), newHighScore)
    commit()
}
```

#### App-Specific files (Internal)
```kotlin
// Reading
val file = File(context.filesDir, filename)

// Writing
val filename = "myfile"
val fileContents = "Hello world!"
context.openFileOutput(filename, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}
```

#### App-Specific files (External)
```kotlin

// Accesing to the app's directory
val externalStorageVolumes: Array<out File> =
    ContextCompat.getExternalFilesDirs(applicationContext, null)
val primaryExternalStorage = externalStorageVolumes[0]

val appSpecificExternalDir = File(context.getExternalFilesDir(), filename)

// Verifiying external disponibility
fun isExternalStorageWritable(): Boolean {
    return Environment.getExternalStorageState() == Environment.MEDIA_MOUNTED
}

fun isExternalStorageReadable(): Boolean {
    return Environment.getExternalStorageState() in
        setOf(Environment.MEDIA_MOUNTED, Environment.MEDIA_MOUNTED_READ_ONLY)
}
```

#### Protocols Versioning

```kotlin
@Singleton
class ProtocolVersionDataStore @Inject constructor(
  @ApplicationContext private val context: Context
) {
  private val dataStore = context.dataStore
  private val gson = Gson()

  // Save versions locally (async)
  suspend fun saveLocalVersions(versions: Map<String, String>) = 
    withContext(Dispatchers.IO) {
      val json = gson.toJson(versions)
      dataStore.edit { it[stringPreferencesKey("protocol_versions_map")] = json }
    }

  // Read saved versions (async)
  suspend fun readLocalVersions(): Map<String, String> = 
    withContext(Dispatchers.IO) {
      val json = dataStore.data.map { it[stringPreferencesKey("protocol_versions_map")] }
        .firstOrNull() ?: return@withContext emptyMap()
      gson.fromJson(json, object : TypeToken<Map<String, String>>() {}.type)
    }
}


```

<details>
<summary>Functionalities: </summary>
<ul>
<li>Reports: This feature will use local storage (for files) to save photos and audios, or even the reports, when the data cannot be upload during eventual connectivity scenarios.
</li>
<center>
<img width="316" height="140" alt="image" src="https://github.com/user-attachments/assets/ba2473f9-8c66-4e13-b3fb-165f07b4eb85" />
<img width="315" height="180" alt="image" src="https://github.com/user-attachments/assets/f6e1fc26-81a2-4741-926a-4aa659cbe63b" />
</center>

<li>Calls: This feature will use local storage (shared preferences) to save data related with the telemetry during eventual connectivity scenarios. </li>
<li>Protocols:  This module uses Kotlin coroutines and DataStore to manage protocol versions asynchronouslyhe UI thread stays free whil.
All read/write operations run on the IO dispatcher, ensuring the UI thread stays free while versioning.</li>
<li>Courses: </li>
<li>Profile: </li>
<li>CPR: This feature will use local storage (shared preferences) to save data related with the telemetry during eventual connectivity scenarios.
</li>
<center>
<img width="322" height="333" alt="image" src="https://github.com/user-attachments/assets/db2146d7-7829-46f8-9689-ee4832c5977a" />
<img width="322" height="333" alt="image" src="https://github.com/user-attachments/assets/f7241610-1874-4657-8008-6824f89d358a" />
</center>
</ul>
</details>

#### Tokens — EncryptedSharedPreferences
```kotlin
@Singleton
class TokenStore @Inject constructor(@ApplicationContext ctx: Context) {
  private val masterKey = MasterKey.Builder(ctx)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM).build()

  private val prefs = EncryptedSharedPreferences.create(
    ctx,
    "secure_tokens",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
  )

  fun token(): String? = prefs.getString("access_token", null)

  fun saveToken(newToken: String) {
    prefs.edit().putString("access_token", newToken).apply()
  }

  fun tryRefresh(): Boolean {
    val refreshed = false 
    if (refreshed) saveToken("new_access_token")
    return refreshed
  }
}
```

### Eventual connectivity
<ol>
<li>Cache, falling back to network</li>
<li>Network only</li>
<li>Network falling back to cache</li>
<li>Cached on network response</li>
<li>Cache then network</li>
<li>Generic fallback</li>
<li>Eventual Connectivity Logging</li>
</ol>
<details>
<summary>Functionalities: </summary>
<ul>
<li>Reports: The reports, photos and audios will be save locally when the device is not connected to internet. Then, when it gets connected again, the data will be upload. There will be some indicators that will inform the user that the reports and all related with them will be save locally until obtain connection again with messages and visual indicators. </li>

<center>
<img width="309" height="509" alt="image" src="https://github.com/user-attachments/assets/b5747268-e675-4547-ac6c-02a181db0581" />
<img width="309" height="509" alt="image" src="https://github.com/user-attachments/assets/9a52d21d-f076-46cd-a994-f89f831644ce" />
</center>

<li>Calls: This feature will be working based on the user connectivity. If the user is connected then it will decide using the locations to determine if the number to call will be the university emergency or the national number. If the user is not connected, then the number used by default will be the university emergency. </li>
<center>

<img width="313" height="307" alt="image" src="https://github.com/user-attachments/assets/d1539b18-632f-4b1c-ba15-8bbc0d64d24c" />
<img width="318" height="208" alt="image" src="https://github.com/user-attachments/assets/1c1b0487-8ca8-47da-af98-c9b0f16112bb" />

</center>

<li>Protocols and Alerts: This component implements an eventual connectivity strategy by logging all user interactions —such as accessing protocols or alerts— When the device is offline, events like protocol_access or alert_access are still captured locally by Firebase Analytics and automatically synchronized once connectivity is restored. This ensures that user behavior data remains consistent and complete even under intermittent network conditions, providing reliable offline tracking and analytics continuity. </li>
<img width="788" height="377" alt="image" src="https://github.com/user-attachments/assets/8562b2aa-2d18-495f-b821-0946d2b47959" />


<li>Courses: </li>
<li>Profile: </li>
<li>CPR: This is a smart feature. Then, it will consume an external API of OpenAI to obtain the instructions and the way of act while a situation that could require the assistance. But, if the used doesn't have connection then it will be used a setted assistance, so the feature could be used even in cases of eventual connectivity. </li>

<center>
<img width="322" height="316" alt="image" src="https://github.com/user-attachments/assets/76883166-88d9-42a6-8ef6-b2ada9dcdaa6" />
<img width="322" height="316" alt="image" src="https://github.com/user-attachments/assets/42e08fd7-9277-4a43-a64e-83c92e1eb9ee" />
</center>
</ul>
</details>

### Caching
<ol>
<li>LRUCache</li>
<li>HashMap</li>
<li>ArrayMap</li>
<li>SparseArray</li>
<li>SparseBooleanArray, SparseIntArray, SparseLongArray</li>
<li>Generic fallback</li>
<li>Firebase</li>
</ol>
Protocols Caching using okHttp y DispatcherIO

```kotlin

@Singleton
class CachedFileDownloader @Inject constructor(
  @ApplicationContext private val context: Context,
  private val okHttpClient: OkHttpClient
) {
  suspend fun downloadFile(url: String, fileName: String): Result<File> =
    withContext(Dispatchers.IO) {
      val file = File(context.cacheDir, fileName)
      if (file.exists()) return@withContext Result.success(file)

      val request = Request.Builder()
        .url(url)
        .cacheControl(CacheControl.FORCE_NETWORK)
        .build()

      val response = okHttpClient.newCall(request).execute()
      if (!response.isSuccessful) return@withContext Result.failure(Exception("Download failed"))

      response.body?.byteStream()?.use { input ->
        FileOutputStream(file).use { output -> input.copyTo(output) }
      }

      Result.success(file)
    }
}

```
<details>

<summary>Functionalities: </summary>
<ul>
<li>Reports: Will use cache to store localy the images and audios before upload them to external storage, or to store the localy when an eventual connectivity scenario happens.
</li>

<center>
<img width="313" height="133" alt="image" src="https://github.com/user-attachments/assets/8bfa9014-8ec1-47f5-8073-f123b5f22afd" />
<img width="313" height="133" alt="image" src="https://github.com/user-attachments/assets/f7d6fa76-6af9-4f14-a9c3-8a39010a2213" />
</center>
<li>Calls: This feature will be not usign cache.</li>
<li>Protocols:This feature uses OkHttp and coroutines to handle protocol downloads efficiently. Files are first checked in local storage, and if not found, downloaded asynchronously from the network and cached for offline use. This approach reduces redundant requests, improves load times, and ensures a responsive user experience even with limited connectivity. </li>

<img width="688" height="277" alt="image" src="https://github.com/user-attachments/assets/b7f960c1-bb15-4075-8cb4-c02d8e0b5ea6" />

<li>Courses: </li>
<li>Profile: </li>
<li>CPR: This feature will use cache to save the most recently used assitance obtained by the external API to send it to evaluate if the answers are accurate.</li>
</ul>
</details>

### Summary

| Feature | Category | Person |
|----------|-----------|--------|
| Upload photos and audios | Multi-thread | David Cepeda |
| Save photos and audio locally | Local Storage | David Cepeda |
| Take photos and record audios | Cache | David Cepeda |
| Decide to call number | Eventual Connectivity | David Cepeda |
| Save reports to upload after | Eventual Connectivity | David Cepeda |
| Decide to use an external API for CPR | Eventual Connectivity | David Cepeda |
| HTTP cache for protocols | Cache | Ivan Avila |
| Check interactions with protocols and alerts while offline | Eventual connectivity | Ivan Avila |
| HTTP cache for protocols | Eventual connectivity | Ivan Avila |
| Store version protocols to check updates | local storage | Ivan Avila |
| Fan‑out map load with coroutines | Multithreading | Mario |
| Count fetch IO into Main with cache fallback | Multithreading | Mario |
| Room markers + outbox | Local storage | Mario |
| DataStore (last count of available brigadists) | Local storage | Mario |
| OkHttp HTTP cache + Coil + LRU | Caching | Mario |







# Ethics-video

https://youtu.be/mtEdvMInCfM