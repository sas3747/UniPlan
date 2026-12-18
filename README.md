# UniPlan – Android Study Planner (CS6051 CW2)

Kotlin + Jetpack Compose app for tracking modules, assessment deadlines and study tasks.
Offline-first (Room), cloud sync (Firebase Auth + Cloud Firestore), UK bank holidays from the
GOV.UK REST API, deadline reminder notifications (WorkManager) and a text-to-speech summary.

---

## 1. Open and run (≈10 minutes)

1. Install a recent **Android Studio** (Ladybug or newer).
2. Unzip the project and open the `UniPlan` folder (File ▸ Open). Let Gradle sync finish.
   If Studio offers to upgrade the Android Gradle Plugin, you can accept or skip; both work.
3. Create an emulator: Device Manager ▸ **Pixel 7**, system image **API 34 or 35 with Google Play**.
4. Press **Run ▶**.

The app runs without Firebase. Before you set Firebase up, the login screen shows a notice and only
**Continue offline** works. Everything else (Room, GOV.UK API, notifications, TTS) works.

## 2. Turn on cloud accounts (Firebase), required to demo login and sync

1. Go to <https://console.firebase.google.com> ▸ **Add project** (e.g. `uniplan-cs6051`). You can turn Analytics off.
2. **Add app ▸ Android**. Package name: `com.uniplan.app`. Register the app.
3. Download **google-services.json** and put it in `UniPlan/app/` (next to `app/build.gradle.kts`).
4. In the console: **Build ▸ Authentication ▸ Get started ▸ Email/Password ▸ Enable**.
5. **Build ▸ Firestore Database ▸ Create database** (choose `eur3`/`europe-west2`, start in production mode).
6. Firestore ▸ **Rules**: paste the rules below and Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Each user can only read/write their own planner data.
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

7. In Android Studio: **File ▸ Sync Project with Gradle Files**, then Run again.

The build applies the Google Services plugin automatically once the JSON file exists
(see `app/build.gradle.kts`).

## 3. Run the tests

| Test | Type | How to run |
|---|---|---|
| `ValidationTest`, `DateUtilsTest` | JVM unit tests | Right-click `app/src/test` ▸ Run, or `./gradlew test` |
| `PlannerDaoTest` | Instrumented Room tests (in-memory DB) | Start emulator, right-click `app/src/androidTest` ▸ Run, or `./gradlew connectedAndroidTest` |

Screenshot the green test results for the report's testing evidence.

---

## 4. Architecture

```
UI (Jetpack Compose screens)  ──observe StateFlow──▶  ViewModels
                                                         │ call
                                                         ▼
                                Repositories (PlannerRepository, HolidayRepository,
                                AuthRepository, SyncRepository)
                                 │            │                 │
                         Room (SQLite)   Retrofit → GOV.UK   Firebase Auth / Firestore
                     single source of truth   (cached in Room)    (backup + multi-device)
```

* **MVVM + Repository pattern**, unidirectional data flow (state down, events up).
* **Manual DI** in `AppContainer` (one instance of each dependency).
* **Offline-first**: the UI only reads Room. Writes set `pendingSync = 1`; `SyncRepository` pushes
  them and pulls newer remote changes (last-write-wins on `updatedAt`). Deletes are soft deletes
  (tombstones) so they also sync. Sync runs after login, after each change, when connectivity
  returns, and from Settings ▸ Sync now.
* Firestore layout: `users/{uid}/modules|assessments|tasks/{id}`.

### Package map

| Package | Contents |
|---|---|
| `data/local` | Room entities, DAOs, `UniPlanDatabase` |
| `data/remote` | Retrofit `BankHolidayApi` + DTOs |
| `data/firebase` | `AuthRepository`, `SyncRepository`, Firestore mappers |
| `data/repository` | `PlannerRepository`, `HolidayRepository` |
| `data/prefs` | `SettingsStore` (SharedPreferences → StateFlow) |
| `notifications` | `ReminderWorker`, `ReminderScheduler`, `NotificationHelper` |
| `ui/*` | One folder per feature (screen + ViewModel), shared `components`, `navigation`, `theme` |
| `util` | `NetworkMonitor`, `DateUtils`, `Validation` |

## 5. Coursework requirements → where they are in the code

| CW2 requirement | Implementation |
|---|---|
| Kotlin | Entire codebase |
| Multiple screens + navigation | 9 destinations in `ui/navigation/UniPlanNavigation.kt`: bottom nav (Dashboard, Modules, Assessments, Planner), plus Login, Holidays, Settings, and edit screens that take an `id` argument |
| User interaction & events | Forms with validation, date picker, dropdowns, segmented buttons, filter chips, checkboxes, swipe-to-delete with Undo, dialogs, unsaved-changes guard |
| Database / persistence | Room (`data/local`), SharedPreferences settings, Firestore cloud copy |
| Internet / network | GOV.UK API via Retrofit (`HolidayRepository`), Firebase Auth + Firestore (`SyncRepository`), live connectivity monitor + offline banner |
| Controlled close | Back on Dashboard → "Exit UniPlan?" dialog; Settings ▸ Exit; both trigger a final sync then `finishAndRemoveTask()`. Sign-out syncs first |
| Extras | Text-to-speech weekly summary, deadline notifications, multi-user (per-UID data), guest mode, bank-holiday/deadline clash warnings, dark theme, accessibility labels |

## 6. Suggested demo data

Modules: `CS6051 Mobile Applications`, `CS6004 Cyber Security`, `CS6P05 Project`.
Assessments: `CW2 Android app & report` (due 18 Dec, 80%), something due tomorrow (to show the amber
label and a notification), and one overdue (to show the red banner).
Tasks: "Record demo video" (High), "Write testing section" (Medium, due this week).
To show a bank-holiday clash, set one assessment due on 25 or 28 Dec.
