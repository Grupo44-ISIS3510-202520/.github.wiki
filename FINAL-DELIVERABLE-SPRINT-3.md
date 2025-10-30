## Enhacements sprint 2:

We made the necessary adjustments based on Mario's feedback:
* Adjustments to the architecture
* Change of all BQ and analytic pipeline
* Validations in registration form (no emojis, maximum number of characters)
* Blocking of the Open AI smart feature button

[Enhancements flutter wiki github](https://github.com/Grupo44-ISIS3510-202520/.github/wiki/SPRINT-2%3A-Improvements)

## Business questions and analytic pipeline:

## Jenifer:
[BQs](url) the pipeline is explained in the enhacements flutter wiki. The process is to load the data from firestore to bigquery, then is consumed by google spreadsheets.

Type 4: Benefits from data – 1 question
*What are the most common times when emergencies occur? Makes easiest the task of assign brigade members and resources in critical moments.
* What are the most common places where emergencies occur? Helps to identify geographical patterns that are useful to planificate and prevent.

Type 1: App’s telemetry
*How often do users use the use current location button?

<img width="639" height="799" alt="image" src="https://github.com/user-attachments/assets/7b34595a-a55a-4255-9351-645e51c89194" />

# SPRINT 2 
## Implemented Features
* One tap emergency button
* Manuals and checklists to do in different cases
* Guides for CPR
* Emergency report

# SPRINT 3 
## Implemented Features
## Implementes Business Questions

## Flutter

### Multithreading - concurrency

* Voice feature using Isolate for OpenAI and TTS 
When the user presses “Voice instructions,” Isolate is used to handle the heavy OpenAI API call and text processing.

* Emergency report saving (background)
send emergency reports asynchronously so the user doesn’t wait (with an isolate).

### Local storage
* Emergency report local saving
allow offline report submission (it's also related to connectivity).


### Eventual connectivity
* Offline first emergency reports
send locally saved reports once network returns.

* Voice fallback: 
maintain smart voice feedback even without connectivity.

* auth retry
automatically retry login or registration if the network drops during authentication.

### Caching

* Cache last OpenAI response: 
Hive box voice_cache storing { type: string, text: string, timestamp: int }

### Summary

| Feature | Category | Person |
|----------|-----------|--------|
| Voice feature using Isolate for OpenAI and TTS | Multithreading - concurrency | Jenn |
| Emergency report saving (background) | Multithreading - concurrency | Jenn |
| Emergency report local saving | Local storage | Jenn |
| Offline first emergency reports | Eventual connectivity | Jenn |
| Voice fallback | Eventual connectivity | Jenn |
| Auth retry | Eventual connectivity | Jenn |
| Cache last OpenAI response | Caching | Jenn |


***

## Kotlin:
### Enhacements sprint 2:
### Business questions and analytic pipeline:
### Multithreading - concurrency
### Local storage
### Eventual connectivity
### Caching