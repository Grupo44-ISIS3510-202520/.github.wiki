# Which are the users that send the most reports? (Jenn)

We created new clean views inside reports_unify_export after the refactor that merged the report data from both the Kotlin and Flutter apps into a single Firestore collection.
This change ensures that all reports now follow the same structure and can be processed together. The new views reports_clean and reports_with_users_clean transform and join the raw data with user information, making it easy to analyze and visualize everything in Google Sheetsconsistent formats.

```mermaid
flowchart TD

    %% ---------------------------
    %% Firestore layer
    %% ---------------------------
    subgraph A["Firestore (Firebase)"]
        A1["users collection"]
        A2["reports collection"]
    end

    %% ---------------------------
    %% BigQuery raw exports
    %% ---------------------------
    subgraph B["BigQuery (Raw Exports)"]
        B1["users_v2_export_raw_latest"]
        B2["reports_unify_export_raw_latest"]
        A1 -->|Daily export| B1
        A2 -->|Daily export| B2
    end

    %% ---------------------------
    %% BigQuery cleaned views
    %% ---------------------------
    subgraph C["BigQuery (Clean Views)"]
        C1["users_v2_export.user_v2_clean"]
        C2["reports_unify_export.reports_clean"]
        C3["reports_unify_export.reports_with_users_clean"]
        
        B1 --> C1
        B2 --> C2
        C1 --> C3
        C2 --> C3
    end

    %% ---------------------------
    %% Visualization layer
    %% ---------------------------
    subgraph D["Google Sheets"]
        D1["Dashboard with charts and maps"]
        D2["Auto-refresh: Daily"]
        C3 --> D1 --> D2
    end
```

## Final dashboard:
<img width="1519" height="538" alt="image" src="https://github.com/user-attachments/assets/6efac2ad-53a6-4655-a1c3-a6355a8f6bf9" />
