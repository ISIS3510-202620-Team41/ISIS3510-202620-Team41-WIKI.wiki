# Sprint 3 - Weeks 04/10/2026 - 31/10/2026

## Changes from Sprint 2 Feedback

Based on the feedback received during Sprint 2, we made the following improvements:
- **Quick Feature Navigation:** We added a quick navigation shortcut menu on the main screen of the mobile application. This allows evaluators and team members to jump directly to any implemented feature on physical devices without needing to navigate through multiple prerequisite screens.
- **Activity Model & Prototype Alignment:** We resolved technical debt on the activities model to match our Figma prototype. Activities now include calculated duration, price, participant capacity limits, place descriptions, and image uploads.

## Implemented Features

| Feature | Kotlin Owner | Flutter Owner | Backend Owner | Status |
|---|---|---|---|---|
| Add Profile Picture Camera | Sebastian | Alejandra | Tomas | Delivered in Sprint 2 |
| Track Recommended Activities Selected During Free Time | Martin | Juan Sebastian | Tomas | Delivered in Sprint 2 |
| Recommend Activities by Nearby Meeting Point | Martin | Alejandra | Tomas | Delivered in Sprint 2 |
| Recommend Activities Based on User Preferences | Martin | Alejandra | Tomas | Delivered in Sprint 2 |
| Add Login Authentication | Sebastian | Juan Sebastian | Tomas | Delivered in Sprint 2 |
| Sync with External Calendars | Martin | Juan Sebastian | Tomas | Delivered in Sprint 2 |
| Setup Local Relational Database (Room / SQLite sqflite) | Martin | Juan Sebastian | Tomas | Delivered in Sprint 3 |
| Eventual Connectivity: Cache-First Activity Browsing & Haversine Distance | Tomas | Juan Sebastian | Tomas | Delivered in Sprint 3 |
| In-Memory LRU Cache (50 entries) & Image Caching (Coil / CachedNetworkImage) | Tomas | Alejandra | Tomas | Delivered in Sprint 3 |
| Eventual Connectivity: Offline Activity Creation Flow & Category Preferences | Martin | Alejandra | Tomas | Delivered in Sprint 3 |
| Local Storage: Camera Photo Disk Files & Key-Value Preferences (DataStore / SharedPreferences) | Martin | Alejandra | Tomas | Delivered in Sprint 3 |
| Eventual Connectivity: Offline Join Queue, Network Monitoring & Background Sync (WorkManager) | Sebastian | Juan Sebastian | Tomas | Delivered in Sprint 3 |
| Hardware Sensors: Real GPS Location & Concurrent Multi-Threaded Distance Calculation | Sebastian | Juan Sebastian | Tomas | Delivered in Sprint 3 |
| UI Alignment with Figma Prototype (Cards, Chips, Capacity 12/20, Price & Multi-Step Flow) | Tomas / Martin | Alejandra | Tomas | Delivered in Sprint 3 |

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

### Managed Scenarios

#### Scenario 1: Offline Activity Browsing / Feed
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **App Behavior:**
- **Demo Video:**

#### Scenario 2: Offline Activity Detail Inspection
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **App Behavior:**
- **Demo Video:**

#### Scenario 3: Offline Join / Action Queueing
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **App Behavior:**
- **Demo Video:**

#### Scenario 4: Offline Activity Creation & Photo Storage
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **App Behavior:**
- **Demo Video:**

#### Scenario 5: Offline Proximity / GPS Location
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **App Behavior:**
- **Demo Video:**

## Local Storage Strategies

### Relational Database
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Kotlin Implementation:**
- **Flutter Implementation:**

### Key-Value & Preferences
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Kotlin Implementation:**
- **Flutter Implementation:**

### Local Files
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Kotlin Implementation:**
- **Flutter Implementation:**

## Multi-Threading Strategies

### Android Kotlin (Coroutines, Dispatchers & WorkManager)
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Implementation Details:**

### Flutter (Isolates, Streams & Async/Await)
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Implementation Details:**

## Caching Strategies

### In-Memory Cache (RAM)
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Implementation Details:**

### Image Cache (RAM & Disk)
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Implementation Details:**

### HTTP Network Cache
- **Where it was added:**
- **Why it was chosen (Rationale):**
- **Implementation Details:**

## Ethics Video

As GitHub has a strict policy when uploading files larger than 10 MB to a wiki page, we decided to upload the video to YouTube to allow the evaluators to review the video easily. However, we also provide a download link to prove this video was not modified after the deadline:

- See Ethics Video on YouTube:
- Download Video:
