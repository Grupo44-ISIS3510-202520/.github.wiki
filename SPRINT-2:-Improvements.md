# Flutter
## Architecture
## Business questions

## Jenifer questions:
Type 4: Benefits from data – 1 question
* What are the most common times when emergencies occur?
Makes easiest the task of assign brigade members and resources in critical moments.

* What are the most common places where emergencies occur?
Helps to identify geographical patterns that are useful to planificate and prevent.

Type 1: App’s telemetry
* How often do users use the use current location button?

**Process**
* This process collects emergency report data from Firestore, stores and transforms it in BigQuery, and finally visualizes it with charts and maps in Google Sheets.
* Both BigQuery and Google Sheets refresh automatically every day, so the dashboard always shows the latest data.

```mermaid
flowchart TD

    subgraph A["Firestore (Firebase)"]
        F1["posts_raw_changelog collection"]
        F2["JSON documents with fields:
        • uid
        • createdAt
        • latitude / longitude
        • placeTime
        • description
        • type
        • isFollowUp"]
        F1 --> F2
    end

    subgraph B["BigQuery (Data Warehouse)"]
        B1["Dataset: g44-moviles.firestore_export"]
        B2["Raw Table: posts_raw_changelog"]
        B3["View: reports_clean"]
        B4["Data transformations:
        • Parse JSON fields
        • Convert UTC → America/Bogota
        • Create columns:
          - date_emergency
          - hour_emergency_label
          - day_of_week
          - geolocation (lat,long or place)
        • Flag used_current_location"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph C["Google Sheets (Dashboard)"]
        C1["Connected via:
        Extensions → BigQuery → Connect to BigQuery"]
        C2["Visual charts:
        • Emergencies by time/day
        • Map of locations (GeoChart)
        • Type of emergencies"]
        C3["Auto refresh: Daily"]
        C1 --> C2 --> C3
    end

    A -->|Daily export| B
    B -->|View auto-updates daily| C
```` 


### Firestore — Data Source

* The application saves all user reports (emergencies) in Firestore.

Each document includes:
* uid (user ID)
* createdAt (timestamp)
* latitude, longitude
* placeTime (manual location text)
* description
* type (emergency type)
* isFollowUp (boolean)
* Export to BigQuery
Firestore automatically exports all collections to BigQuery in the dataset: g44-moviles.firestore_export.posts_raw_changelog
This dataset contains every document change, including inserts, updates, and deletes.

### BigQuery — Data Cleaning and Transformation
We use BigQuery to:
* Clean and organize the raw Firestore JSON
* Convert timestamps to Colombian time (UTC-5)
* Prepare fields for analysis and dashboards
* Also we created a custom view was created: g44-moviles.firestore_export.reports_clean

Main Transformations (view)

* Extract key fields from Firestore JSON (uid, type, latitude, longitude, etc.)
* Convert createdAt to a proper timestamp
Create new columns for analysis:
* date_emergency → date only (YYYY-MM-DD)
* hour_emergency → hour only (HH:MM:SS)
* hour_emergency_label → formatted as HH:00
* day_of_week → name of the weekday (Monday, Tuesday…)
* used_current_location → TRUE if coordinates exist
* location_key → uses coordinates if available, otherwise placeTime
* geolocation → combined "latitude,longitude" text (used for maps)

Refresh Schedule: The dataset is configured to refresh once per day to keep data up to date with Firestore.

### Google Sheets — Visualization
Connection in Google Sheets:
Extensions → BigQuery → Connect to BigQuery

<img width="1644" height="1077" alt="image" src="https://github.com/user-attachments/assets/d34ea23d-aec9-478d-bcb3-1c2d995e8dc2" />


Project: g44-moviles, dataset: firestore_export, view: reports_clean

<img width="592" height="883" alt="image" src="https://github.com/user-attachments/assets/ee005e5d-c13f-49f5-b12a-e918b01c0e87" />


## Smart feature