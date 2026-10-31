# Sprint 3 - Weeks 04/10/2026 - 31/10/2026

## Changes from Sprint 2 Feedback

Based on the feedback received during Sprint 2, we made the following improvements:
- **Quick Feature Navigation:** We added a quick navigation shortcut menu on the main screen of the mobile application. This allows evaluators and team members to jump directly to any implemented feature on physical devices without needing to navigate through multiple prerequisite screens.
- **Activity Model & Prototype Alignment:** We resolved technical debt on the activities model to match our Figma prototype. Activities now include calculated duration, price, participant capacity limits, place descriptions, and image uploads.

## Implemented Features

| Feature | Kotlin Owner | Flutter Owner | Backend Owner |
|---|---|---|---|
| Setup Local Relational Database (Room / SQLite sqflite) | Martin | Juan Sebastian | Tomas |
| Eventual Connectivity: Cache-First Activity Browsing & Haversine Distance | Tomas | Juan Sebastian | Tomas |
| In-Memory LRU Cache (50 entries) & Image Caching (Coil / CachedNetworkImage) | Tomas | Alejandra | Tomas |
| Eventual Connectivity: Offline Activity Creation Flow & Category Preferences | Martin | Alejandra | Tomas |
| Local Storage: Camera Photo Disk Files & Key-Value Preferences (DataStore / SharedPreferences) | Martin | Alejandra | Tomas |
| Eventual Connectivity: Offline Join Queue, Network Monitoring & Background Sync (WorkManager) | Sebastian | Juan Sebastian | Tomas |
| Hardware Sensors: Real GPS Location & Concurrent Multi-Threaded Distance Calculation | Sebastian | Juan Sebastian | Tomas |
| UI Alignment with Figma Prototype (Cards, Chips, Capacity 12/20, Price & Multi-Step Flow) | Tomas / Martin | Alejandra | Tomas |

## BQ Questions

| BQ | Type | Analytics Engine Owner | Rationale |
|---|---|---|---|
| **BQ-6:** How much time do students spend from opening the app to selecting an activity? | Type 2 | Sebastian | Measures how quickly students find something to do, helping identify confusion or hesitation in our recommendation flow. |
| **BQ-7:** How often do joined activities fit strictly within the user's available free time? | Type 2 | Martin | Evaluates recommendation accuracy by checking the percentage of selected activities whose duration is within the student's free break. |
| **BQ-8:** Which features or screens are accessed by less than 40% of active users? | Type 3 | Juan Sebastian | Identifies neglected screens and tools over a 7-day period to improve app navigation and feature discoverability. |
| **BQ-9:** Which activity categories and activities have the highest demand across campus time slots for commercial partnerships? | Type 4 | Tomas | Groups student activity selections into campus time windows (UTC-5 Bogotá) to show local cafes and businesses when and what students want to do. |
| **BQ-10:** How does network quality (Wi-Fi vs Cellular vs Offline Sync) affect loading latency and activity conversion rates? | Type 5 | Alejandra | Compares user engagement and load times across different connection types, verifying how much offline support improves the user experience. |

## Eventual Connectivity Strategies and Scenarios

### Strategy Overview

Our mobile applications use an offline-first architecture. The app treats local storage and memory caches as the primary source of truth, allowing students to browse activities and details immediately without waiting for the network. When an internet connection is available, the app refreshes local data quietly in the background. If a user performs an action while offline, the request is saved in a local queue and synchronized automatically once connectivity is restored.

### Managed Scenarios
#### Scenario 1: Offline Activity Browsing / Feed
- **Where it was added:** In `MainActivity.kt`, `RecommendationsViewModel.kt`, and `ActivityRepository.kt` in Kotlin. In `activity_service.dart`, `activity_local_repository.dart`, and `app_database.dart` in Flutter
- **Why it was chosen (Rationale):** Students opening the app during short breaks need to see activities immediately. They should not have to wait for network requests, especially when campus Wi-Fi is weak or when opening the app offline.
- **App Behavior:** The app checks the local cache and Room database first, loading activities in under 50 milliseconds. If the phone is offline, the app shows an offline banner and displays the cached activity cards with categories, price, and capacity. When the connection returns, it quietly refreshes the list in the background.
- **App Behavior (Flutter):** The app saves downloaded activities in SQLite through ActivityLocalRepository. When offline, it retrieves these records through ActivityService and displays the available cached activities. If location coordinates are available, it can also filter and sort them by distance.
- **Demo Video:**

https://github.com/user-attachments/assets/b3ea3207-efda-4c3b-a84e-98ced7dbe838



#### Scenario 2: Offline Activity Detail Inspection
- **Where it was added:** In `ActivityDetailActivity.kt` and `ActivityRepository.kt` in Kotlin. In `activity_service.dart`, `activity_local_repository.dart`, and `activity_image_cache_service.dart` in Flutter.
- **Why it was chosen (Rationale):** When a student taps an activity card while offline, they need to read all the information (location, description, price, capacity, and photo) without seeing a network error or an empty screen.
- **App Behavior:** The detail screen loads the full activity from memory or local database with zero delay. Coil shows the cached photo from disk. If GPS location is available, the app calculates the distance to the activity locally using the Haversine formula instead of asking the server. 
- **App Behavior (Flutter):** When opening an activity previously downloaded, the app retrieves its information from the local SQLite database using its activity ID. It also reuses the locally stored image when available, allowing users to inspect cached activity details without requesting them again from the server.Previously downloaded remote images are also handled through the image caching mechanism, allowing the application to reuse cached photos instead of requesting them again from the server.
- **Demo Video:**

https://github.com/user-attachments/assets/520fe82b-5d63-4afd-ac3d-180a729380f7



#### Scenario 3: Offline Join / Action Queueing
- **Where it was added:** In `ActivityRepository.kt`, `PendingActionRepository.kt`, `PendingAction.kt`, `PendingActionEntity.kt`, `PendingActionDao.kt`, `SyncWorker.kt`, `SyncScheduler.kt`, `ConnectivityObserver.kt`, `ActivityDetailActivity.kt` and `MainActivity.kt` in Kotlin. In `home_view_model.dart`, `pending_actions_repository.dart`, and `pending_actions_sync_service.dart` in Flutter.
- **Why it was chosen (Rationale):** Students join activities on campus, where connectivity drops constantly. Losing a join because the network blinked would make the app unreliable exactly when it matters, so the action is stored locally and the phone takes responsibility for delivering it.
- **App Behavior (Kotlin):** Tapping “Unirme” offline responds instantly: Room marks the activity as joined with a pendingSync flag and the button reads “Inscrito (pendiente de sincronizar)”. The request is queued in the pending_actions table, so it survives closing the app. WorkManager then waits on a NetworkType.CONNECTED constraint and sends the join as soon as a network appears, clearing the flag and the queued row. A 4xx is dropped since resending would get the same answer; a 5xx or dropped connection retries with exponential backoff up to five attempts.
- **App Behavior (Flutter):** When a join request fails due to a temporary network problem, the app saves it in SQLite with the user ID, activity ID, and request data. When connectivity returns, PendingActionsSyncService checks authentication and retries pending actions. Successful requests are removed from the queue, while retryable failures remain stored for the next synchronization attempt.
- **Demo Video:**

https://github.com/user-attachments/assets/04b913a5-8a40-4ecf-b651-e101c2fe353c


#### Scenario 4: Offline Activity Creation & Photo Storage
- **Where it was added:** In `CreateActivityStep1Activity.kt`, `CreateActivityStep3Activity.kt`, `ActivityPhotoStorage.kt`, `PendingActionRepository.kt`, `SyncWorker.kt`, and `ApiService.kt`.
- **Why it was chosen (Rationale):** Students might lose connectivity while creating an activity. Saving the activity details and its photograph locally prevents the work from being lost and allows synchronization afterward.
- **App Behavior (Kotlin):** The camera saves a UUID-named JPEG under files/activities/. If the user creates the activity offline, Room queues its details and photo path. Once connectivity returns, WorkManager creates the activity, uploads its photograph separately, and removes the local file after successful upload.
- **App Behavior (Flutter):** Uses PhotoStorageService to save camera photos in the application's private documents directory. Each image receives a unique UUID-based filename, allowing it to remain available after the application closes, the project also includes SQLite storage and a pending actions repository for offline operations. However, the complete offline activity creation and automatic synchronization flow in Flutter is still pending.

- **Demo Video:** 

https://github.com/user-attachments/assets/42639e92-c41c-436b-af72-c0dcaff09c6d





#### Scenario 5: Offline Proximity / GPS Location
- **Where it was added:** In `LocationProvider.kt`, `NearbyActivitiesViewModel.kt`, `NearbyMeetingPointScreen.kt`, and `ActivityRepository.kt` in Kotlin. In `location_service.dart`, `distance_calculator.dart`, and `haversine.dart` in Flutter.
- **Why it was chosen (Rationale):** Finding something to do nearby is the one thing a student needs precisely when connectivity is worst walking between buildings or off campus. The phone already knows where it is and already has activities stored, so the search should not depend on the server at all.
- **App Behavior (Kotlin):** Comes from the device sensor through FusedLocationProviderClient, and only the radius is left to choose. The permission is requested when the user taps Search, and coarse location is accepted since a few hundred metres of error is irrelevant for a kilometre-wide radius. Without connection, the activities stored in Room are filtered against the current position: the database is read on Dispatchers.IO and the Haversine distances are recomputed on Dispatchers.Default, so the UI thread never blocks. Results are sorted nearest first, an amber note reports that they came from local data.
- **App Behavior (Flutter):** The app first requests the current GPS position. If unavailable, it tries the last known position and then a location saved in SharedPreferences. Cached locations older than 24 hours are rejected. The app uses the available coordinates to calculate activity distances in a background isolate, avoiding unnecessary work on the UI thread.
- **Demo Video:**

https://github.com/user-attachments/assets/e74ca5d9-0905-4a18-ae4f-8eef54d24c4f


## Local Storage Strategies

### Relational Database
- **Where it was added:** In activity recommendations and browsing, activity details, offline activity creation, and activity joining.
- **Why it was chosen (Rationale):** A relational database allows the application to store structured activity information and pending operations persistently. This ensures users can continue accessing information and performing certain actions even when their internet connection is unavailable.
- **Kotlin Implementation:** Room on SQLite, AppDatabase.kt, entities, DAOs, repositories, and the activities, pending_actions, and user_preferences tables.
- **Flutter Implementation:** The application uses SQLite through the `sqflite` package, managed by `AppDatabase` and accessed through dedicated repositories. The database contains three main tables: `activities`, which stores downloaded activity information such as title, description, category, location, coordinates, image URL, and local image path; `pending_actions`, which stores operations waiting to be synchronized with the backend, including their type, payload, status, and retry attempts; and `user_preferences`, which stores user-specific category preferences and scores. `ActivityLocalRepository` provides methods to insert, update, retrieve, and delete cached activities, while `PendingActionsRepository` manages the lifecycle of queued actions. The database also uses indexes to improve queries and version-based migrations to update its structure without losing existing data.

### Key-Value & Preferences
- **Where it was added:** In user authentication, session persistence, activity preferences, and synchronization management.
- **Why it was chosen (Rationale):** Key-value storage is suitable for small pieces of user-specific information that do not require a relational structure. It allows settings and session information to persist across application restarts without requiring access to the backend.
- **Kotlin Implementation:** Three different key-value stores are used, each for a different kind of small data. AppPreferences.kt uses Jetpack DataStore to keep the signed-in user’s id and the timestamp of the last successful synchronization, exposed as flows so screens react when they change. TokenStore.kt keeps the session tokens in SharedPreferences, encrypted by TokenCipher.kt with AES-GCM and a key held in the Android Keystore, so the tokens are unreadable even if the file is extracted from the device. Analytics.kt uses its own SharedPreferences file to hold the pending event queue and the user id, which is what lets events survive the app being closed before they could be sent. All of it persists across restarts and is cleared on logout.
- **Flutter Implementation:** The application uses `SharedPreferences` to persist small values that need to remain available between application restarts. `AuthService` stores the access and refresh tokens using the `access_token` and `refresh_token` keys, allowing the authentication session to be recovered without requiring the user to log in again immediately. `LocationService` stores the last known latitude, longitude, and timestamp, allowing the application to reuse a recent location when GPS is unavailable. Cached locations older than 24 hours are rejected. Additionally, `SharedPreferencesAnalyticsEventQueue` stores analytics events that have not yet been successfully sent to the backend, preventing them from being lost when the application closes. User category preferences are stored separately in SQLite through `UserPreferencesRepository`.

### Local Files
- **Where it was added:** In activity creation, particularly when capturing photographs and preparing activities for offline synchronization.
- **Why it was chosen (Rationale):** Local file storage allows photographs to be preserved directly on the device while internet connectivity is unavailable. This prevents captured images from being lost before they can be uploaded to the backend.
- **Kotlin Implementation:** Files are used for the things too large to keep in a database. ActivityPhotoStorage.kt creates UUID-named JPEGs under files/activities/, and AvatarImage.kt does the same for the profile picture, resizing it to 1024 px and re-encoding it before saving so a modern camera photo does not waste storage or upload time. FileProvider is what lets the system camera write into the app’s private folder without exposing it to other apps. Room keeps only the path while the item is pending, since photos do not belong inside a database row. ApiClient.kt also configures two disk caches  for HTTP responses and for images through Coil which is what makes previously seen activities and their photos render offline. Once WorkManager confirms an upload, the local copy is deleted.
- **Flutter Implementation:** The application uses `path_provider` to access its private application support directory and store downloaded activity images locally. `ActivityImageCacheService` downloads images, validates the HTTP response and image content type, and saves them using filenames associated with activity IDs. The resulting file paths are stored in the `local_image_path` column of the activities table, allowing `ActivityService` to reuse previously downloaded images instead of requesting them again. The service also checks whether cached files still exist before reusing them. Additionally, `HttpCacheService` uses `dio_cache_interceptor` and `FileCacheStore` to persist HTTP responses on disk. This allows cached responses to be returned when network requests fail, reducing repeated downloads and improving access to previously retrieved information.

## Multi-Threading Strategies

### Android Kotlin (Coroutines, Dispatchers & WorkManager)
- **Where it was added:** In `ActivityRepository.kt`, `RecommendationsViewModel.kt`, and `ActivityDetailActivity.kt` for asynchronous data handling.
- **Why it was chosen (Rationale):** Reading local storage, making network requests, and calculating distances can freeze the main thread, leading to dropped frames or screen lag.
- **Implementation Details:** We use Kotlin Coroutines with `withContext(Dispatchers.IO)` for database and network queries. We switch back to `Dispatchers.Main` to update Compose state variables safely. Heavy math operations like Haversine distance calculations are computed asynchronously on background threads.

### Flutter (Isolates, Streams & Async/Await)

- **Where it was added:** In `distance_calculator.dart`, `haversine.dart`, `activity_service.dart`, and `activity_local_repository.dart`.
- **Why it was chosen (Rationale):** Distance calculations and asynchronous operations should not block the main UI thread, especially when processing multiple activities or accessing local and remote data.
- **Implementation Details:** Flutter uses `compute()` to execute activity distance calculations in a background isolate, including radius filtering and sorting. Network, database, location, and file operations use `async/await` and `Future`. Additionally, `ActivityLocalRepository` exposes a `Stream` through `watchAll()` to notify the UI when local activity records change.

## Caching Strategies

### In-Memory Cache (RAM)
- **Where it was added:** In `ActivityMemoryCache.kt` and integrated into `ActivityRepository.kt` in Kotlin. In `activity_image_cache_service.dart`, `activity_service.dart`, and `activity_record.dart` in Flutter.
- **Why it was chosen (Rationale):** Storing recently viewed activities in RAM gives instant retrieval (under 0.1 milliseconds) and avoids querying the SQLite database or the network repeatedly. Sized at 50 items, it consumes only about 30 KB of memory, which carries zero risk of memory issues.
- **Implementation Details (Kotlin):** Built using `LinkedHashMap` configured with `accessOrder = true` and a fixed limit of 50 items. When the 51st item is inserted, `removeEldestEntry` automatically discards the least recently accessed activity. All cache operations are synchronized for thread safety.
- **Implementation Details (Flutter):** Implemented an explicit ActivityMemoryCache using a LinkedHashMap to store recently accessed activity records in memory,the cache has a maximum capacity of 50 entries and follows the Least Recently Used (LRU) eviction strategy.
Whenever an activity is accessed, its position is updated to reflect its most recent use. When the cache exceeds its maximum capacity, the least recently accessed activity is automatically removed, the cache is integrated into ActivityLocalRepository, which checks the in-memory cache before querying SQLite. This reduces repeated database queries and improves activity retrieval performance.

### Image Cache (RAM & Disk)
- **Where it was added:** In `ApiClient.kt`, `MainActivity.kt`, and `ActivityDetailActivity.kt` using Coil in Kotlin.
- **Why it was chosen (Rationale):** Images take up the most network bandwidth. Caching images locally ensures activity photos display instantly when offline and prevents redownloading the same images repeatedly.
- **Implementation Details (Kotlin):** Configured a global Coil `ImageLoader` using 25% of available application RAM for memory caching and 25 MB on disk in `context.cacheDir/image_cache/`. This holds around 125 activity images for offline use.
- **Implementation Details (Flutter):** Implemented image caching using CachedNetworkImage and flutter_cache_manager. The ActivityImage widget handles remote activity images and reuses cached versions to avoid unnecessary network requests, images are cached in memory and on disk, allowing previously downloaded activity photos to be displayed when the device is offline. Additionally, ActivityImageCacheService stores downloaded images in the application's private support directory, using activity IDs to identify the files, the local image paths are stored in SQLite through the local_image_path field, allowing the application to reuse locally stored images when available.

### HTTP Network Cache
- **Where it was added:** In the Spring Boot backend (`ActivityController.java`) and the Android client (`ApiClient.kt`) in Kotlin. In `http_cache_service.dart` and `auth_service.dart` in Flutter.
- **Why it was chosen (Rationale):** Standard HTTP caching lets the client reuse valid responses directly from disk, saving mobile data and device battery.
- **Implementation Details (Kotlin):** The backend sends `Cache-Control: public, max-age=300` headers. The Android `OkHttpClient` has a 10 MB disk cache and uses an offline interceptor with `only-if-cached` and `max-stale=86400` (24 hours) so cached responses are returned when there is no internet.
- **Implementation Details (Flutter):** Configured Dio with `dio_cache_interceptor` and `FileCacheStore` to persist HTTP responses in the application's local storage. The cache uses `CachePolicy.request` and `hitCacheOnNetworkFailure: true`, allowing cached responses to be returned when network requests fail. A user-specific cache key separates personalized responses between accounts. The cache is cleared when the user logs out. Authenticated GET requests use this mechanism, while other request types do not use this HTTP cache configuration.

## Ethics Video

As GitHub has a strict policy when uploading files larger than 10 MB to a wiki page, we decided to upload the video to YouTube to allow the evaluators to review the video easily. However, we also provide a download link to prove this video was not modified after the deadline:

- [See Ethics Video in YouTube](https://youtu.be/Jbh4nErn6Mw)
- [Download Video](https://raw.githubusercontent.com/ISIS3510-202620-Team41/ISIS3510-202620-Team41-WIKI/main/EthicsVideo3-Team41%20Compressed.mp4)
