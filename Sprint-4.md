# Sprint 4 - Weeks 01/11/2026 - 28/11/2026

## Changes from Sprint 3 Feedback

Based on the feedback received during Sprint 3, we introduced a structured bottom navigation bar (`Home`, `Activities`, `Deals`, `Profile`) in Kotlin alongside direct shortcuts from the home screen to `Nearby` and `Amigos` (`FriendScheduleMatrixScreen`), allowing users and evaluators to reach every feature in a single tap without traversing prerequisite screens.

We also expanded our analytics instrumentation and local storage reliability. The app now emits `matrix_viewed` and `create_plan` events from the friend availability flow (`BQ-13`), enrollment confirmation and cancellation transitions (`BQ-12`), plan creation attempt and outcome context (`BQ-14`), and commercial deal interaction events, while hardening Room schema migrations (`Migrations.kt` / `MigrationTest.kt`) and adding disk capacity checks.

## Value Proposition Justification

### Original Proposal (Sprint 1)
In Sprint 1, our value proposition centered on helping university students make the most of every gap between classes by automatically cross-referencing schedules with friends, discovering nearby activities and dining options filtered by remaining break duration and preferences, and avoiding restaurant lines through pre-orders and exclusive campus offers. Our proposed revenue model focused on a 5%–10% commission on to-go orders and deal redemptions, priority placement for local campus businesses, and institutional university partnerships.

### Comparison with Final Implementation
Comparing that initial vision to our final Sprint 4 product, the core schedule coordination loop is fully realized through Google Calendar and `.ics` import (`Sprint 2`), real-time free-gap detection, and the multi-threaded `FriendScheduleMatrixScreen` (`Sprint 4`), eliminating manual coordination over messaging apps. Activity discovery, creation, and retention are supported by preference-ranked recommendations, GPS proximity filtering, multi-step activity creation with photos (`Sprint 3`), `MyActivities` / `PersonalAgenda` (`Sprint 4`), and the `CampusDeals` catalog (`Sprint 4`).

Our analytics pipeline confirms how both user value and monetization goals are validated in a single SQLite database (`analytics.db`): engagement and conversion BQs (`BQ-3`, `BQ-6`, `BQ-7`, `BQ-12`, `BQ-13`, `BQ-14`) measure whether students actually find and complete plans during their breaks, while commercial BQs (`BQ-9`, `BQ-11`) reveal peak campus demand by time slot and commercial voucher redemption behavior.

**Collected Data Summary:**

Production telemetry collected from the deployed Analytics Engine (`GET /metrics/summary` on `2026-11-28`, UTC-5 Bogotá) validates both core user demand and monetization hypotheses while pinpointing clear optimization targets. Across `67` recorded activity selections, overall demand is led by `DEPORTES` and concentrates in the morning window (`06:00–12:00`, `35` selections with `16` in `DEPORTES` and `14` in `CULTURA`), while afternoon gaps (`14:00–18:00`, `14` selections) shift toward `CULTURA` (`64.3%`). Segmenting by free gap duration (`categoryByFreeTime`), longer breaks of `120+` minutes generate the majority of selections (`43` of `57` timed selections, led by `DEPORTES` at `48.8%` and `CULTURA` at `34.9%`), whereas `0–30` minute breaks lean toward `CULTURA` (`60.0%`), giving local campus partners actionable time-slot and duration targeting. Regarding recommendation relevance, `50.7%` (`34/67`) of selections fit strictly inside the user's available gap (`ENTRETENIMIENTO` at `85.7%`, `CULTURA` at `51.9%`, while `DEPORTES` overflows in `59.4%` of selections), achieving a `13.9%` selection rate across `410` shown recommendations (`timeToSelect` median `p50 = 4.32 s`, `average = 26.7 s`, with `61.8%` decided in `0–10 s`).

On runtime quality and adoption, `cold_start` loading times (`174` samples) reach a median of `487 ms` (well under the `1,000 ms` target) despite tail outliers pulling the mean to `2,510.6 ms` (`p95 = 9,065 ms`), and recommendation latency stays close to `1 s` across network tiers (`940.4 ms` on `good`, `1,204.8 ms` on `fair`, and `1,219.3 ms` on `poor`). Overall app reliability stands at `6.59%` crash rate across `956` views (`63` crashes), heavily skewed by legacy Flutter errors in `Profile` (`20.26%`, `46/227`) and `ActivityPlace` (`13.79%`, `4/29`) while `Home` (`2.26%`), `Activities` (`0.61%`), `ActivityDetail` (`0.0%`), `Login` (`0.0%`), and `Register` (`0.0%`) remain stable and `FriendAvailability` records `4.72%` (`6/127`). Finally, over the trailing 7-day window (`6` active users), `50.0%` (`3/6`) opened `FriendAvailability`, though newly instrumented end-to-end conversion funnels (`friendAvailabilityImpact`: `0` plans after consulting availability vs `13` direct plans, `cancellationRate`: `0/0`, `dealBreakFunnel`: `0` break voucher events) and `14` screens/features below the `40%` `featureAdoption` threshold still reflect the fresh rollout of Sprint 4 tracking endpoints rather than mature steady-state usage.

## Micro-Optimization Strategies

### Kotlin — Primitive Time Arithmetic & Compose Recomposition Control (Tomás)
**Where it was added:** In `FriendScheduleModels.kt` (`TimeInterval`, `ScheduleConcurrencyEngine`) and `FriendScheduleMatrixScreen.kt`.

**Why it was chosen (Rationale):** Intersecting schedules across multiple friends in nested loops using `ZonedDateTime` or `OffsetDateTime` creates hundreds of short-lived heap allocations that trigger frequent Garbage Collection pauses, while filtering lists directly in the Compose body without `derivedStateOf` or `LazyColumn` keys causes redundant recompositions.

**Implementation Details:** To eliminate heap churn, `TimeInterval.parseIsoToMinutes` slices ISO-8601 strings directly into primitive `Int` minutes from midnight (`0..1440`) inside the $N$-way intersection loops. In Compose, `FriendScheduleMatrixScreen` caches gap duration filtering with `derivedStateOf` and assigns deterministic keys (`"${it.interval.startMinutes}_${it.interval.endMinutes}"`) to `LazyColumn` items.

**Supporting Code:**

```kotlin
// FriendScheduleModels.kt
data class TimeInterval(val startMinutes: Int, val endMinutes: Int) {
    companion object {
        fun parseIsoToMinutes(isoString: String): Int {
            val tIndex = isoString.indexOf('T')
            if (tIndex == -1 || isoString.length < tIndex + 6) return 0
            val hour = isoString.substring(tIndex + 1, tIndex + 3).toIntOrNull() ?: 0
            val minute = isoString.substring(tIndex + 4, tIndex + 6).toIntOrNull() ?: 0
            return (hour * 60 + minute).coerceIn(0, 1440)
        }
    }
}
```
```kotlin
// FriendScheduleMatrixScreen.kt
val filteredGaps by remember(state.matrixResult, state.filterMinMinutes) {
    derivedStateOf {
        state.matrixResult?.fullOverlapGaps?.filter {
            it.durationMinutes >= state.filterMinMinutes
        } ?: emptyList()
    }
}
```

**Profiling Evidence (Before):** Running an unoptimized build (`OffsetDateTime` / `ZonedDateTime` parsing and intersection inside nested loops, direct list filtering in Compose without `derivedStateOf`, and `LazyColumn` items without `key`) across ~40 seconds of switching dates, toggling friends, and filtering gaps in `FriendScheduleMatrixActivity` produced heavy JVM heap churn and redundant UI work. Android Studio's Memory Profiler (`Track Memory Consumption`) recorded **`1,159,055` heap allocations**, **`663,762` deallocations**, **`378 MB` total memory (`25.8 MB` Java heap)**, and **7 Garbage Collector sweeps**, while `Layout Inspector` counted **`55` recompositions** on `FriendScheduleMatrixScreen`, **`55` recompositions** on `LazyColumn`, and **`17` recompositions** on `ConcurrencyMetricBadge`.

<img width="1402" height="400" alt="image" src="https://github.com/user-attachments/assets/c5859696-e36b-43bc-b314-c1313bca3a14" />
<img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/50da8fcb-ba16-47eb-9a38-3b5da892f729" />


**Profiling Evidence (After):** With primitive minute arithmetic (`TimeInterval.parseIsoToMinutes`), `remember` + `derivedStateOf`, and deterministic `LazyColumn` keys enabled under the exact same interaction flow, heap allocations dropped by **60.9%** to **`453,719`**, deallocations fell by **98.3%** to **`10,953`**, Java heap footprint decreased by **19.8%** (`314.6 MB` total / **`20.7 MB` Java heap**), and GC events dropped from **7 to 3** (**-57.1%**). In `Layout Inspector`, recompositions decreased by **56.4%** on `FriendScheduleMatrixScreen` (**`55 -> 24`**), **67.3%** on `LazyColumn` (**`55 -> 18`**, with `6` skipped), and **76.5%** on `ConcurrencyMetricBadge` (**`17 -> 4`**, with `20` skipped).

<img width="1405" height="406" alt="image" src="https://github.com/user-attachments/assets/227d22d3-b83e-468a-a7ff-88e34ca659b5" />
<img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/af644816-f2b5-45de-9a82-3d6cf888b27b" />

### Kotlin — Image Decoding Optimization through Coil (Martin)

**Where it was added:** In `ActivityPhotoPreview.kt`, `CreateActivityStep1Activity.kt`, and `CreateActivityStep3Activity.kt` in Kotlin.

**Why it was chosen (Rationale):** During the activity creation flow, the same photograph is displayed across multiple steps. Repeatedly decoding the original image consumes unnecessary CPU resources and generates redundant bitmap allocations. Reusing previously decoded images reduces processing overhead and improves responsiveness when navigating between screens.

**Implementation Details:** `ActivityPhotoPreview` centralizes image loading through Coil's shared image loader. Steps 1 and 3 use consistent preview dimensions and memory cache keys, allowing Coil to reuse the previously decoded bitmap instead of decoding the original photograph again.

Each photograph is stored with a unique UUID-based file path, ensuring that replacing a photograph generates a different cache key and prevents stale previews. Coil's disk and network caching are explicitly disabled for these requests because the original photograph is already persisted in local storage.

This optimization reduces redundant image decoding while preserving the offline functionality of the activity creation flow.

**Supporting Code:**

```kotlin
// ActivityPhotoPreview.kt
return ImageRequest.Builder(context)
    .data(photo)
    // Each capture has a new UUID path, so retakes never reuse the previous bitmap.
    .memoryCacheKey("activity-photo-preview:${photo.absolutePath}")
    .memoryCachePolicy(CachePolicy.ENABLED)
    // The original is already stored locally for the upload queue.
    .diskCachePolicy(CachePolicy.DISABLED)
    .networkCachePolicy(CachePolicy.DISABLED)
    .size(width, height)
    .scale(Scale.FILL)
}
```

**Runtime Verification:** Manual Logcat inspection confirmed that Step 1 initially loads the photograph from `DISK`, while Step 3 retrieves the decoded image from `MEMORY_CACHE`. This behavior was verified for both the original photograph and its replacement while the device was offline.

**Profiling Evidence (Before):** Android Studio's Java/Kotlin Method Recording profiler recorded a total wall-clock time of 62.931 ms for `showActivityPhoto()`. The original implementation used synchronous `ImageView.setImageURI()`, with `decodeDrawable()` accounting for 59.307 ms of recorded execution time.
<img width="1000" alt="Before optimization profiling" src="https://github.com/user-attachments/assets/345e2ef5-da36-48ff-92bb-d38305613028" />


**Profiling Evidence (After):** Following the integration of Coil, the recorded total wall-clock time of `showActivityPhoto()` was 17.039 ms. Image loading is now delegated to Coil through asynchronous requests, reducing the synchronous workload on the main thread.
<img width="1000" alt="After optimization profiling" src="https://github.com/user-attachments/assets/dfeb4062-42b8-4b37-82f3-88a96a411e38" />


The optimized recording shows 72.9% less aggregate wall-clock time in `showActivityPhoto()`. Since invocation counts were not normalized and Coil performs image loading asynchronously, this observation should not be interpreted as a controlled measurement of overall image-loading performance.



Additional Logcat verification confirmed that previously decoded photographs are retrieved from `MEMORY_CACHE` when navigating between Steps 1 and 3, avoiding redundant image decoding on cache hits.
<img width="1000" alt="Coil memory cache verification" src="https://github.com/user-attachments/assets/50395e14-165e-4623-978f-807b945b56b3" />

**Related Issue:** [#57](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/57).

**Pull Request:** [#59](https://github.com/ISIS3510-202620-Team41/Kotlin-main/pull/59).


### Kotlin — Three-Level Catalog Reads & Allocation-Free Cache Sizing (Sebastián)

**Where it was added:** In `DealRepository.kt (catalogSnapshot)`, `cache/DealsMemoryCache.kt`, and `CampusDealsActivity.kt` (LazyColumn).

**Why it was chosen (Rationale):** Every entry into CampusDeals re-read the whole deals table from SQLite, even when the user had just left that same screen — a disk round trip on the critical path of a screen users open several times per session. Two secondary costs compounded it: a LinkedHashMap sized to its own entry cap rehashes at 75 % occupancy, exactly when the cache starts being useful; and a LazyColumn without stable keys rebuilds every card when the list is filtered by category.

**Implementation Details:** catalogSnapshot() reads through three levels — memory, then Room, then network — returning not only the catalogue but where it came from and how long it took, so the optimisation is measurable from the UI rather than inferred. DealsMemoryCache wraps TimedCache with a 10-minute TTL and an 8-entry cap; the backing LinkedHashMap is sized (maxEntries / 0.75) + 1 so it never rehashes, and accessOrder = true makes eviction LRU rather than FIFO. Invalidation is write-triggered in the five places the catalogue changes (refresh, seed, and the three redemption paths) instead of waiting for the TTL. In Compose, LazyColumn items carry the deal id as a stable key.

**Supporting Code:**

```kotlin
// DealRepository.kt — three levels, measured
suspend fun catalogSnapshot(): CatalogSnapshot = withContext(Dispatchers.IO) {
    val startedAt = System.nanoTime()

    DealsMemoryCache.get()?.let { cached ->
        return@withContext CatalogSnapshot(cached, CatalogSource.MEMORY, elapsedSince(startedAt))
    }

    val fromDisk = dealDao.activeDeals(nowIso()).first()
    DealsMemoryCache.put(deals = fromDisk)

    CatalogSnapshot(fromDisk, CatalogSource.DISK, elapsedSince(startedAt))
} 
```

```kotlin
// TimedCache.kt — initial capacity derived from the load factor, so the table never rehashes
private val entries = object : LinkedHashMap<K, Entry<V>>(
    (maxEntries / LOAD_FACTOR).toInt() + 1,   // not maxEntries: that rehashes at 75 %
    LOAD_FACTOR,
    true                                       // accessOrder -> LRU, not FIFO
) {
    override fun removeEldestEntry(eldest: MutableMap.MutableEntry<K, Entry<V>>?): Boolean {
        val full = size > maxEntries
        if (full) stats.recordEviction()
        return full
    }
}
```

```kotlin
// CampusDealsActivity.kt — stable keys so category filtering does not rebuild every card
items(state.deals, key = { it.id }) { deal ->
    DealCard(deal = deal, fits = state.breakState.fits(deal.minutesNeeded), ...)
}
```
Automated verification: DealRepositoryCacheTest instruments the DAO and counts disk reads — two consecutive queries cost one read, ten queries still cost one. Disabling the cache lookup turns three tests red, which is what proves the test measures the optimisation and not something else.

**View in the app:**

Before:

<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/a5842986-cb1e-429a-829d-fa58c5885819" />

After:

<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/058cb1a6-96b8-43b8-861f-d17f86eead2f" />


**Profiling Evidence (Before):**
Android Studio Profiler, Track Memory Consumption (Java/Kotlin Allocations). Time range of the first catalogue load, filtered by DealEntity: 21 allocations, 11 live instances — the entities are built from SQLite on every entry.

<img width="921" height="308" alt="image" src="https://github.com/user-attachments/assets/0b5c12a2-9bda-43c2-9edf-3fa0936d514b" />

**Profiling Evidence (After):**
Same filter over the second load's time range: 0 allocations, with Total Count still at 11. The objects are still alive in memory and were not rebuilt — DealsMemoryCache served the list without touching the database.

<img width="921" height="309" alt="image" src="https://github.com/user-attachments/assets/030cc51f-5236-419e-a7c1-f56d5fc350c0" />


**Related Issue:** #43

**Pull Request:** #55

### Flutter — Micro-Optimizations
Where it was added:

In calendar_screen.dart, within the _CalendarScreenState class, specifically in the activity filtering and calendar rendering logic.

Why it was chosen (Rationale):

The calendar repeatedly searched through the complete activity list to identify which activities belonged to the selected date and which days should display activity indicators. This caused unnecessary iterations and repeated date parsing whenever the screen was rebuilt. The optimization was introduced to reduce redundant processing and improve calendar rendering performance.

Implementation Details:

A date-based grouping strategy was implemented using a Map<DateTime, List<JoinedActivityRecord>>. Activities are now grouped by their local calendar date, allowing the application to retrieve activities for a selected day and check whether a date contains activities through direct map lookups.

The grouped structure is recalculated only when the activity list changes or the pending-enrollment filter is modified. Activities are also sorted within each date group.

This replaces repeated full-list filtering and searching with a single grouping operation followed by efficient date lookups.

Supporting Code:
- _rebuildActivitiesByDay(): Groups activities by date and applies the enrollment filters.
- _activitiesForSelectedDay(): Retrieves activities for the selected date using the map.
- _hasActivity(): Checks whether a date contains activities using containsKey().
- AnimatedBuilder: Updates the grouped data when the ViewModel triggers a rebuild.

**Profiling Evidence (Before):**
<img width="1600" height="433" alt="WhatsApp Image 2026-11-28 at 1 59 13 AM" src="https://github.com/user-attachments/assets/1205afa8-c4bf-48a7-8179-c95e43ddae72" />

**Profiling Evidence (After):**
<img width="1600" height="546" alt="WhatsApp Image 2026-11-28 at 2 08 53 AM" src="https://github.com/user-attachments/assets/b21cca4a-7740-48b2-b03d-80fe2e9d2627" />

### Reuse of Numeric Normalization Bounds (Juan Sebastián)

**Where it was added** 
The micro-optimization was implemented in the activity comparison worker, which performs the numerical normalization of activities before calculating their final weighted scores. Which is located at `lib/services/activity_comparison_worker.dart`, where the optimization is located in the numerical normalization process, specifically in the handling of duration, price, distance and available capacity.

**Why it was chosen (Rationale)**
The original implementation recalculated the minimum and maximum values of each numerical criterion every time an activity was normalized.

Since these values are shared by all activities in the same comparison, recalculating them for every activity introduces redundant operations.

For a comparison involving 10 activities and 4 numerical criteria, the original implementation could perform up to 40 iterations to calculate minimum and maximum values, in addition to repeatedly creating temporary lists.

The optimization calculates the minimum and maximum values only once per criterion and reuses them for every activity.

This strategy was chosen because:

- It reduces repeated iterations over the same numerical data.
- It avoids repeatedly allocating temporary lists during normalization.
- It preserves the existing normalization formula and scoring behavior.
- It is isolated within the worker, without requiring changes to the UI, ViewModel or comparison service.

**Implementation Details:**
The optimization consists of three main changes.

First, a private class was introduced to store the minimum and maximum values of a numerical criterion. Second, a helper function calculates these bounds in a single iteration over the available values. Finally, the worker calculates the bounds before iterating through the activities and reuses them during normalization.

The optimization applies to the following criteria:

- Duration: lower values are better.
- Price: lower values are better.
- Distance: lower values are better.
- Available capacity: higher values are better.

The normalization formula, weighted score calculation and final ranking remain unchanged.

**Supporting Code:**

**Before — recalculating bounds for every activity:**

```dart
// activity_comparison_worker.dart
final available = values.whereType<double>().toList(growable: false);
if (available.isEmpty) return null;

final minimum = available.reduce(math.min);
final maximum = available.reduce(math.max);
```

**After — calculate bounds once and reuse them**

```dart
// activity_comparison_worker.dart
class _NumericBounds {
  const _NumericBounds({
    required this.minimum,
    required this.maximum,
  });

  final double minimum;
  final double maximum;
}

_NumericBounds? _calculateBounds(Iterable<double?> values) {
  double? minimum;
  double? maximum;

  for (final value in values.whereType<double>()) {
    minimum = minimum == null ? value : math.min(minimum, value);
    maximum = maximum == null ? value : math.max(maximum, value);
  }

  if (minimum == null || maximum == null) return null;

  return _NumericBounds(minimum: minimum, maximum: maximum);
}

// activity_comparison_worker.dart — calculate once per criterion
final durationBounds = _calculateBounds(durations.values);
final priceBounds = _calculateBounds(prices.values);
final distanceBounds = _calculateBounds(distances.values);
final capacityBounds = _calculateBounds(capacities.values);

// activity_comparison_worker.dart — reuse precomputed bounds
int? _normalizeNumeric(
  _NumericBounds? bounds,
  double? value, {
  required bool lowerIsBetter,
}) {
  if (value == null || !value.isFinite || bounds == null) return null;

  final minimum = bounds.minimum;
  final maximum = bounds.maximum;

  if (minimum == maximum) return 100;

  final ratio = lowerIsBetter
      ? (maximum - value) / (maximum - minimum)
      : (value - minimum) / (maximum - minimum);

  return (ratio.clamp(0.0, 1.0) * 100).round();
}
```

**Profiling Evidence (Before):**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/c7a42377-1de3-4508-84d2-95668a3f7980" />
<img width="1000" height="287" alt="image" src="https://github.com/user-attachments/assets/22d29a09-ab8a-4c52-a929-ac8c69b4a8ab" />
<img width="1000" height="294" alt="image" src="https://github.com/user-attachments/assets/b6d8da2f-b7b5-43c0-83b6-540377268e7a" />
<img width="1000" height="305" alt="image" src="https://github.com/user-attachments/assets/eacb1ee8-fd17-42b2-b854-f90ecae5efe0" />


**Profiling Evidence (After):**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/c8201309-ba85-4a1e-b8e7-80ad0c113551" />
<img width="1000" height="245" alt="image" src="https://github.com/user-attachments/assets/b4f18812-cbe5-4e98-ade7-bb49b4313a62" />
<img width="1000" height="266" alt="image" src="https://github.com/user-attachments/assets/67b51213-02ba-4c31-a4eb-8d8b478af0c6" />
<img width="1000" height="240" alt="image" src="https://github.com/user-attachments/assets/f709666e-148a-48a7-8b0d-c2b9a8980dda" />


## New Views (Sprint 4)

| Teammate | Platform | View | Description |
|---|---|---|---|
| Tomas | Kotlin | `FriendScheduleMatrixScreen` (`FriendScheduleMatrixActivity.kt`) | Interactive multi-friend schedule intersection matrix with date chips, friend multi-select chips, CPU performance badge, shared/partial gap cards, and daytime timeline matrix. |
| Martin | Kotlin | `MyActivitiesScreen` | Account-scoped enrollment management with confirmed and pending enrollments, offline cancellation, cancellation history, and cached activity thumbnails. |
| Martin | Kotlin | `PersonalAgendaScreen` | Offline monthly calendar with daily activity listings, enrollment status indicators, persistent preferences, LRU caching, and `.ics` calendar export. |
| Martin | Kotlin | `ActivityDetailActivity` (Enhanced) | Extended activity details with offline enrollment cancellation, persistent enrollment states, and synchronization upon reconnection. |
| Martin | Kotlin | Home / Recommendations (Enhanced) | Persistent enrollment states and offline enrollment actions, with pending synchronization indicators and account-scoped membership reconciliation. |
| Sebastian | Kotlin | `CampusDealsActivity` (`CampusDealsScreen`) | Commercial campus deals and discount vouchers catalog with break-aware filtering and redemption. |
| Juan Sebastian | Flutter | `ActivityComparisonScreen` | Activity comparison workspace supporting 2–10 activities, six configurable comparison criteria, weighted scoring, explainable rankings, concurrent computation, cached results, and offline comparison using locally available activity data. |
| Juan Sebastian | Flutter | `MyJoinedActivitiesScreen` | Account-scoped joined activities management with locally persisted enrollment records, confirmed and pending enrollment states, offline JOIN/LEAVE actions, synchronization indicators, and reconciliation with the backend. |
| Alejandra | Flutter |`CalendarScreen` `ActivityReminders`|Development of the CalendarScreen view, for viewing registered activities by date, and the ActivityRemindersScreen view, for configuring activity reminders and notifications. Both help users organize their plans. |

## Implemented Features

### Sprint 2 Features
| Feature | Kotlin Owner | Flutter Owner | Backend Owner |
|---|---|---|---|
| Add Profile Picture Camera | Sebastian | Alejandra | Tomas |
| Track Recommended Activities Selected During Free Time | Martin | Juan Sebastian | Tomas |
| Recommend Activities by Nearby Meeting Point | Martin | Alejandra | Tomas |
| Recommend Activities Based on User Preferences | Martin | Alejandra | Tomas |
| Add Login Authentication | Sebastian | Juan Sebastian | Tomas |
| Sync with External Calendars (Google Calendar & `.ics`) | Martin | Juan Sebastian | Tomas |

### Sprint 3 Features
| Feature | Kotlin Owner | Flutter Owner | Backend Owner |
|---|---|---|---|
| Setup Local Relational Database (`Room` / SQLite `sqflite`) | Martin | Juan Sebastian | Tomas |
| Eventual Connectivity: Cache-First Activity Browsing & Haversine Distance | Tomas | Juan Sebastian | Tomas |
| In-Memory LRU Cache (50 entries) & Image Caching (`Coil` / `CachedNetworkImage`) | Tomas | Alejandra | Tomas |
| Eventual Connectivity: Offline Activity Creation Flow & Category Preferences | Martin | Alejandra | Tomas |
| Local Storage: Camera Photo Disk Files & Key-Value Preferences (`DataStore` / `SharedPreferences`) | Martin | Alejandra | Tomas |
| Eventual Connectivity: Offline Join Queue, Network Monitoring & Background Sync (`WorkManager`) | Sebastian | Juan Sebastian | Tomas |
| Hardware Sensors: Real GPS Location & Concurrent Multi-Threaded Distance Calculation | Sebastian | Juan Sebastian | Tomas |
| UI Alignment with Figma Prototype (Cards, Chips, Capacity `12/20`, Price & Multi-Step Flow) | Tomas / Martin | Alejandra | Tomas |

### Sprint 4 Features
| Feature | Kotlin Owner | Flutter Owner | Backend Owner |
|---|---|---|---|
| Shared Friend Schedule Matrix & Concurrent $N$-Way Gap Intersection Engine | Tomas | | Tomas (`/api/friends/schedules`) |
| Account-Scoped Room Enrollment Persistence & Offline Enrollment Action Queue ([#41](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/41)) | Martin | | |
| My Activities, Enrollment History & Offline Cancellation ([#42](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/42)) | Martin | Juan Sebastian | |
| Concurrent Thumbnail Prefetching & Offline Coil Disk Caching ([#48](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/48)) | Martin | | |
| Personal Offline Agenda, Preferences DataStore, Calendar File Export & Bounded LRU Cache ([#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51)) | Martin | Alejandra | |
| Coil Memory Caching for Activity Creation Photo Previews ([#57](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/57)) | Martin | | |
| Commercial Campus Deals Catalog, Break Detection & Deal Caching (`CampusDeals` / `DealsMemoryCache`) | Sebastian | | Sebastian (`/api/deals`)|
| Activity Comparison Workspace & Concurrent Comparison Processing | | Juan Sebastián | |
| Joined Activities Bounded LRU Memory Cache (Flutter)| | Juan Sebastián | |
| Profile Photo Local Persistence, Offline Upload Queue & Avatar Synchronization | Sebastian| Juan Sebastián | |
| Activity Comparison Workspace & Concurrent Comparison Processing | | Juan Sebastián | Juan Sebastian (GET /api/activities/nearby) |

## BQ Questions

| BQ | Type | Analytics Engine Owner | Rationale |
|---|---|---|---|
| **BQ-11:**   What is the interaction and redemption rate of commercial deals during student breaks between classes? (`deal_break_funnel.py`) | Type 3 | Sebastian |Measures whether students engage with commercial deals more during the gaps between their classes than at other times. It is the question that prices advertising space: if a deal shown during a break is redeemed several times more often, the team can charge merchants more for that slot, and students receive offers when they can actually use them. |
| **BQ-12:** What is the enrollment cancellation rate and average advance notice time before scheduled activities? (`cancellation_rate.py`) | Type 3 | Martin | Measures student enrollment reliability and how far in advance cancellations happen, enabling better reminder timing and capacity planning. |
| **BQ-13:** How does consulting friend availability (`FriendScheduleMatrix`) impact group plan creation compared to direct browsing? (`friend_availability_impact.py`) | Type 3 | Tomas | Compares conversion rates and computes the Lift Factor between users who inspect shared friend schedules (`viewed` / `matrix_viewed`) and those who select plans directly. |
| **BQ-14:** What multivariable combinations of free-time duration, location, and available friends drive successful plan creation? (`plan_creation_success.py`) | Type 5 | Juan Sebastian | Evaluates which contextual conditions lead to completed plan creation versus abandoned attempts (`plan_creation_attempted`). |
| **BQ-15:** Micro-optimization impact on jank frames reduction and memory footprint | Type 1 | Alejandra | Compares application performance before and after micro-optimizations, measuring the percentage reduction in janky frames and heap memory usage.|

## Eventual Connectivity Strategies and Scenarios

### Strategy Overview

In Sprint 4, every newly added feature extends our offline-first architecture. Read flows rely on bounded in-memory caches, local relational storage (`Room` / `sqflite`), and HTTP disk caches (`OkHttp` / `Dio`) so screens render immediately without blocking on network timeouts, while write operations are persisted locally and synchronized asynchronously when connectivity is restored.

Regarding Flutter, in the Sprint 4, the three Flutter features developed extend the app's offline-first behavior. Each feature uses a strategy suited to its data and operations: locally cached activities and comparison results, persistent enrollment records with pending synchronization, and locally stored profile photos with a persistent upload queue.

Read operations prioritize locally available data so the interface can remain usable without waiting for network requests. When connectivity is restored, the application refreshes data or synchronizes pending operations. The UI distinguishes cached, stale, pending, and synchronized information where applicable.

### Managed Scenarios

#### Scenario 1: Offline Friend Schedule Availability Matrix
**Where it was added:** In `FriendScheduleMatrixActivity.kt`, `FriendScheduleMatrixScreen.kt`, `FriendScheduleViewModel.kt`, `FriendScheduleRepository.kt`, and `FriendScheduleModels.kt` in Kotlin.

**Why it was chosen (Rationale):** Students coordinate group breaks between classes where campus Wi-Fi frequently drops. They need to view friends' schedules and recompute shared free windows even without an active connection.

**App Behavior (Kotlin):** `ApiFriendScheduleRepository` combines OkHttp's 10 MB disk cache (`only-if-cached, max-stale=86400` when offline) with a thread-safe in-memory `ConcurrentHashMap` fallback keyed by date. When `state.isOffline` is true, `FriendScheduleMatrixScreen` displays a `"Modo Offline"` badge and explanatory banner while `ScheduleConcurrencyEngine` keeps computing $N$-way intersections and duration filters locally on `Dispatchers.Default`. Analytics events (`matrix_viewed`, `create_plan`) are queued on disk by `Analytics.kt` and flushed later.

**Demo Video:**

https://github.com/user-attachments/assets/4f56a7d3-2a12-450d-9d9c-5991e96db8a2

#### Scenario 2: Offline Enrollment History, Cancellation & Personal Agenda

**Where it was added:** In `MyActivitiesScreen.kt`, `PersonalAgendaScreen.kt`, `ActivityDetailActivity.kt`, `PendingActionRepository.kt`, `UserEnrollmentEntity.kt`, `UserEnrollmentDao.kt`, `AgendaViewModel.kt`, `AgendaCalendarExporter.kt`, `AgendaPreferencesStore.kt`, and `RecommendationsViewModel.kt` in Kotlin.

**Why it was chosen (Rationale):** Students need to consult and manage their scheduled activities even when campus connectivity is unreliable. Losing internet access should not prevent them from checking their agenda, reviewing enrollment history, joining activities or cancelling existing enrollments.

**App Behavior (Kotlin):** Enrollments are scoped per user account (`userId`) and persisted locally in Room across application restarts, with defensive response handling ensuring that missing or invalid membership payloads from the backend do not overwrite existing local enrollment history.

* **Online:** Enrollment changes across Home/Recommendations, `ActivityDetailActivity` and `MyActivitiesScreen` synchronize with the backend and update the local Room database.
* **Offline:** Users can consult stored enrollments, queue join or cancellation requests in the local `pending_actions` Room table via `PendingActionRepository`, and view pending synchronization indicators on affected activities.
* **Reconnection:** WorkManager (`SyncWorker`) automatically processes queued operations once connectivity returns. Confirmed joins clear their pending status, while confirmed cancellations move into the enrollment history.
* **Personal Agenda:** `PersonalAgendaScreen` runs offline against locally stored Room data, allowing users to navigate months, inspect scheduled activities, filter pending enrollments, restore their selected calendar date, and export confirmed enrollments as an `.ics` file without internet access. Agenda preferences are persisted per account using Preferences DataStore.

**Related Issues:** [#41](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/41), [#42](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/42), [#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51).

**Demo Video:** 


https://github.com/user-attachments/assets/a434d076-5eae-4833-b2b0-88f3300d5009



#### Scenario 3: Offline Campus Deals & Deal Redemption
**Where it was added:**
In `CampusDealsActivity.kt`, `DealsViewModel.kt`, `DealRepository.kt`, `DealEntity.kt`, `DealDao.kt`, `Migrations.kt` (MIGRATION_5_6), `PendingAction.kt` (REDEEM_DEAL, RedeemDealPayload), `PendingActionRepository.kt`, and `SyncWorker.kt` in Kotlin.

**Why it was chosen (Rationale):**
A coupon is redeemed standing at a merchant's counter, phone in hand and often with no signal inside the building. That is precisely the moment the network fails and precisely the moment the data has to be there. A catalogue that only exists while online is useless for what the user actually needs it for.

**App Behavior (Kotlin):**
The screen always reads from Room, never from the network, so it renders instantly and works the same with or without connectivity; the repository refreshes that table separately when there is a connection. Offline, the catalogue still shows with an amber banner, and redeeming is queued in pending_actions before the screen updates — the other way round, a crash in between would leave a "redeemed" badge with nothing to send. The queued action's id is built from the user and the deal, so repeated taps never produce two redemptions, and the backend returns the same code if one arrives twice. When connectivity returns, SyncWorker delivers it and turns the badge green; the context of the student's free time travels inside the saved action instead of being recalculated on arrival, since a redemption made between classes may be delivered hours later and would otherwise record the wrong moment.

**Demo Video:**

https://github.com/user-attachments/assets/04f60948-adb3-4b68-bb2d-ff243ec5876f


#### Scenario 4: Offline Activity Comparison Workspace
**Where it was added:**
- `lib/screens/activity_comparison_screen.dart`
- `lib/viewmodels/activity_comparison_view_model.dart`
- `lib/services/activity_comparison_service.dart`
- `lib/services/activity_comparison_worker.dart`
- `lib/cache/activity_comparison_cache.dart`
- Reuses the existing local activity repository.

**Why it was chosen (Rationale):**

Activity comparison should remain available even when the user has no internet connection. Requiring a network request every time the user opens the comparison screen or changes the comparison criteria would make the feature unreliable under intermittent connectivity.

A local cache also avoids recalculating comparisons when the same activities and criteria are selected again. The comparison calculation is independent of the network once the required activity data is available.

**App Behavior (Flutter):**
- The screen loads previously downloaded activities from local persistence.
- Users can select between 2 and 10 activities and compare them using configurable criteria and weights.
- Comparison results are stored in `ActivityComparisonCache`, allowing valid previous calculations to be reused.
- Cache keys consider the selected activities, criteria, weights, preferences, and reference location to avoid reusing incompatible results.
- If the device is offline, cached comparison results can still be displayed, including potentially stale results.
- The interface indicates when data is offline or outdated.
- When connectivity returns, the ViewModel triggers a refresh of nearby activities and recalculates the comparison when necessary.
- Comparison calculations use compute() to execute the scoring workload separately from the UI thread.
- Older asynchronous calculations are prevented from overwriting results belonging to a more recent selection.

**Demo Video:**

https://github.com/user-attachments/assets/a893f40f-bf29-49a0-9713-e2cb40289e4f

#### Scenario 5: Offline My Joined Activities & Enrollment Synchronization
**Where it was added:**
- `lib/screens/my_joined_activities_screen.dart`
- `lib/viewmodels/joined_activities_view_model.dart`
- `lib/repositories/joined_activities_repository.dart`
- `lib/models/joined_activity_record.dart`
- `lib/cache/joined_activity_lru_cache.dart`
- `lib/database/app_database.dart`
- Reuses the existing `PendingActionsSyncService` and pending_actions infrastructure.

**Why it was chosen (Rationale):**

Users need to consult their enrolled activities even when connectivity is unavailable. Additionally, joining or leaving an activity should not require an immediate successful network request.

Local relational persistence keeps enrollment information available between application sessions, while a pending action queue allows enrollment changes to be reconciled with the Backend once connectivity returns.

**App Behavior (Flutter):**
- The screen follows a cache-first strategy, loading locally stored enrollment information before relying on the network.
- Enrollment relationships are persisted in SQLite, associated with both `userId` and `activityId`.
- The repository isolates enrollment information by user, preventing cached records from different accounts from being mixed.
- A bounded LRU cache (`JoinedActivityLruCache`) keeps recently accessed enrollment information available in memory and limits memory consumption.
- Users can consult previously stored joined activities while offline.
- `JOIN` and `LEAVE` operations performed offline are recorded in the existing `pending_actions` queue.
- The interface distinguishes confirmed enrollments from operations pending synchronization.
- When connectivity returns, `PendingActionsSyncService` processes pending enrollment operations.
- Once synchronization succeeds, the local enrollment state is updated to reflect the Backend response.
- Recoverable synchronization failures preserve pending operations for subsequent retries.

**Demo Video:**

https://github.com/user-attachments/assets/85605485-4edb-4482-8b73-de58527fdcc4

#### Scenario 6: Offline Profile Photo Storage & Avatar Synchronization
**Where it was added:**
- `lib/screens/profile_screen.dart`
- `lib/screens/edit_profile_sheet.dart`
- `lib/viewmodels/profile_view_model.dart`
- `lib/services/photo_storage_service.dart`
- `lib/services/avatar_sync_service.dart`
- `lib/models/pending_avatar_upload.dart`
- `lib/repositories/pending_avatar_uploads_repository.dart`
- `lib/database/app_database.dart`

**Why it was chosen (Rationale):**

Profile photos should remain accessible even when the device is offline. Updating a profile photo should also provide immediate feedback rather than forcing the user to wait for a successful upload.

Persisting the selected image locally and maintaining a separate pending upload record allows the application to display the new photo immediately and synchronize it with the Backend later.

**App Behavior (Flutter):**
- The application stores profile photos locally using `PhotoStorageService`.
- When the profile is loaded, the ViewModel retrieves the locally stored avatar before completing the remote profile request.
- The interface can display the local avatar when the network is unavailable.
- When a user selects a new photo, it is stored locally and immediately displayed as the current avatar.
- The upload is registered in the `pending_avatar_uploads` SQLite table with its user association and synchronization status.
- The avatar is marked as pending until the Backend confirms the upload.
- `AvatarSyncService` listens for connectivity changes and starts synchronization when the device reconnects.
- Uploads are processed for the authenticated user, avoiding synchronization under a different account.
- Recoverable errors, such as timeouts and network failures, return the upload to a pending state for later retry.
- Permanent failures are represented explicitly so the user can identify that the upload did not complete.
- After a successful upload, the local avatar reference is updated with the remote URL and the completed pending operation is removed.
- The application also supports exporting the locally available avatar to the device gallery.

**Demo Video:**

https://github.com/user-attachments/assets/0cefd37e-6cdc-4a20-8cf5-3edc244dc155

## Local Storage Strategies

### Relational Database

**Where it was added:** In `UserEnrollmentEntity.kt`, `UserEnrollmentDao.kt`, `AppDatabase.kt`, `Migrations.kt`, and `PendingActionRepository.kt` in Kotlin.

**Why it was chosen (Rationale):** Enrollments require persistent, structured, account-specific storage that remains accessible offline and integrates with cached activity records.

**Kotlin Implementation:** Room serves as the local source of truth for both **My Activities** and **Personal Agenda** through the `user_enrollments` table (`UserEnrollmentEntity`):

* **Composite Primary Key & Activity Relationship:** Uses a composite primary key consisting of `userId` and `activityId` to isolate records per account and join with cached activities via reactive `Flow` queries in `UserEnrollmentDao`.
* **Enrollment States:** Tracks confirmed enrollments, pending enrollments, and pending cancellations locally so the UI accurately reflects queued offline actions before synchronization completes.
* **History Timestamps:** Records `enrolledAt` and `canceledAt` timestamps to preserve enrollment and cancellation history across application sessions.
* **Safe Database Migrations:** Explicit schema migrations in `Migrations.kt` and `AppDatabase.kt` preserve existing user enrollments, cached activities, and queued actions across app updates.

**Runtime Evidence — Enrollment Persistence:** Android Studio's Database Inspector shows the `user_enrollments` table storing confirmed enrollments, pending cancellations, and historical cancellations alongside their corresponding account identifiers and timestamps.

<img width="1000" alt="Room enrollment states and cancellation history" src="https://github.com/user-attachments/assets/9a16be80-eeae-42a0-80f3-a1f69a5344a3" />


**Runtime Evidence — Offline Action Queue:** The `pending_actions` table demonstrates how join, cancellation, and activity creation requests are persisted locally while awaiting synchronization with the backend.

<img width="1000" alt="Room pending offline action queue" src="https://github.com/user-attachments/assets/e04ae4b6-73b6-4577-8936-47fc04de81dd" />


**Related Issues:** [#41](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/41), [#42](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/42).


**Flutter Implementation:**

Where it was added: In lib/screens/calendar_screen.dart, using LocalDatabaseFacade, JoinedActivitiesViewModel, and JoinedActivitiesRepository to retrieve activity and enrollment information from the local SQLite database. Additionally, lib/screens/activity_reminders_screen.dart uses SharedPreferences to persist reminder settings, while NotificationService retrieves joined activities from SQLite to schedule notifications.

Why it was chosen (Rationale): SQLite provides persistent local storage for joined activities, allowing students to access their previously loaded schedules even when offline. This also enables the notification service to retrieve locally stored activities when scheduling reminders. SharedPreferences is used separately to preserve reminder settings across application sessions.

### Key-Value & Preferences

**Where it was added:** In `AgendaPreferencesStore.kt`, `AgendaViewModel.kt`, and `PersonalAgendaScreen.kt` in Kotlin.

**Why it was chosen (Rationale):** Small user preferences do not require an entire relational table and should persist across application restarts without connectivity.

**Kotlin Implementation:** Uses an account-scoped **Preferences DataStore** (`AgendaPreferencesStore`) with reactive preference observation and persistent settings. Preferences are isolated per user account and updated purely on-device without requiring a backend request:

* `showPending`: Controls whether pending enrollments and pending cancellations appear in the agenda.
* `rememberDate`: Controls whether the agenda restores the previously selected date.
* `selectedEpochDay`: Stores the selected calendar date independently of the device's time zone.

**Related Issue:** [#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51).

**Flutter Implementation:**
Where it was added:In lib/screens/calendar_screen.dart, using the SharedPreferences package to store the user's calendar preferences through the keys calendar_remember_selected_date and calendar_selected_date.

Why it was chosen :Users may want to return to the same date they were previously consulting. Saving the selected date and the preference to remember it provides a more consistent experience when reopening the calendar.
ActivityReminders
Where it was added:In lib/screens/activity_reminders_screen.dart, using SharedPreferences to store the following Boolean preferences:
- activity_reminders_enabled
- reminder_one_day
- reminder_one_hour
- reminder_fifteen_minutes
Why it was chosen :Users have different preferences regarding when they want to receive activity notifications. Key-value storage provides a simple way to save these settings locally and restore them when the application is reopened.

### Local Files — Calendar Export

**Where it was added:** In `AgendaCalendarExporter.kt`, `MainActivity.kt`, and `PersonalAgendaScreen.kt` in Kotlin.

**Why it was chosen (Rationale):** Students should be able to export their scheduled activities to external calendar applications without requiring internet access.

**Kotlin Implementation:** Calendar export operates completely offline using locally stored Room data, enabling users to export their schedule without internet connectivity. `AgendaCalendarExporter` filters exclusively for confirmed enrollments, excluding pending joins and pending cancellations, and serializes the activity metadata into the standard iCalendar (`.ics`) format.

File generation executes asynchronously on `Dispatchers.IO` to avoid blocking the main thread, writing the `.ics` file into application-private storage. Once created, the app generates a content URI with temporary read permissions via `FileProvider` and launches Android's native share sheet so the user can share or import the file into compatible calendar applications.

**Related Issue:** [#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51).

## Multi-Threading Strategies

### Android Kotlin (Coroutines, Dispatchers & WorkManager)

#### Schedule Intersection Engine (Tomás)

**Where it was added:** In `FriendScheduleModels.kt` (`ScheduleConcurrencyEngine`) and `FriendScheduleViewModel.kt` in Kotlin.

**Why it was chosen (Rationale):** Computing $N$-way schedule intersections across multiple friends (including $N-1$ partial overlap subsets) involves iterative interval parsing, sorting, merging, and scanning that must stay off the `Main` thread to preserve 60 FPS scrolling.

**Implementation Details:** `FriendScheduleViewModel` launches network fetches inside `viewModelScope.launch`, then `ScheduleConcurrencyEngine.computeMatrix` explicitly switches to the CPU worker pool via `withContext(Dispatchers.Default)`. Inside `coroutineScope`, participant interval parsing/merging and $N-1$ partial overlap evaluations run in parallel using `async` and `awaitAll`, reporting elapsed execution time (`executionTimeMs`) and available CPU cores (`activeThreads`).

#### Concurrent Thumbnail Prefetching (Martin)

**Where it was added:** In `ActivityThumbnailPrefetcher.kt`, `App.kt`, and `MainActivity.kt` in Kotlin.

**Why it was chosen (Rationale):** Activity cards display remote thumbnails that should be prefetched for smooth scrolling and offline availability without blocking the `Main` thread or creating unbounded simultaneous downloads.

**Implementation Details:** `ActivityThumbnailPrefetcher` uses Kotlin coroutines with bounded concurrency, limiting execution to three simultaneous image requests. This allows thumbnails to download concurrently while limiting network and resource pressure. Prefetching is lifecycle-aware, allowing outstanding requests to be canceled when the associated scope is canceled. Downloaded images populate Coil's shared disk cache, allowing cached thumbnails to be reused without additional network requests, including while offline.

**Related Issue:** [#48](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/48).

#### Background Calendar File Generation (Martin)

**Where it was added:** In `AgendaCalendarExporter.kt`, `MainActivity.kt`, and `PersonalAgendaScreen.kt` in Kotlin.

**Why it was chosen (Rationale):** Serializing scheduled enrollments and writing `.ics` files involves disk I/O that should execute off the `Main` thread to maintain UI responsiveness.

**Implementation Details:** Unlike the concurrent multi-request execution used for thumbnail prefetching, calendar export relies on sequential background execution. `AgendaCalendarExporter` switches to `Dispatchers.IO` via `withContext(Dispatchers.IO)` to perform file serialization and private-storage writes off the UI thread before returning control to launch Android's native share sheet.

**Related Issue:** [#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51).

### Flutter (Isolates, Streams & Async/Await)

**Where it was added:**

The concurrency and asynchronous execution strategies were implemented primarily in the following files:
- `lib/services/activity_comparison_worker.dart`
- `lib/services/activity_comparison_service.dart`
- `lib/viewmodels/activity_comparison_view_model.dart`
- `lib/viewmodels/joined_activities_view_model.dart`
- `lib/services/avatar_sync_service.dart`
- `lib/viewmodels/profile_view_model.dart`

**Why it was chosen (Rationale):**

The Activity Comparison feature performs several computationally intensive operations, including data normalization, distance calculations, criterion scoring, weighted contributions, and ranking. Executing these calculations on the main UI isolate could affect interface responsiveness.

Additionally, the new screens and profile synchronization depend on asynchronous operations such as database access, network requests, and connectivity monitoring. These operations should not block the UI while waiting for external resources or synchronization events.

Implementation Details:

1. Background Comparison Processing with Isolates

ActivityComparisonService uses Flutter's compute() function to execute the comparison algorithm in a separate isolate through compareActivitiesInWorker().
- Data Transfer: Activity records, comparison weights, preferences, and reference coordinates are serialized into a transferable payload.
- Parallel Execution: The comparison worker runs independently of the main UI isolate.
- Scoring: It calculates normalized values for six criteria: duration, category, price, location, distance, and capacity.
- Ranking: Each activity receives a weighted score and criterion-level explanations. Results are sorted before being returned.
- UI Responsiveness: The main isolate awaits the worker's result without performing the computational workload itself.
This prevents the comparison calculation from directly blocking UI rendering.

2. Reactive Connectivity and Synchronization with Streams

The implementation uses Dart Streams to react to connectivity and synchronization events.
- `ActivityComparisonViewModel` subscribes to connectivity changes and triggers an activity refresh when the device reconnects.
- `JoinedActivitiesViewModel` listens to connectivity changes and synchronization events from `PendingActionsSyncService`, allowing the screen to update enrollment states after pending operations are processed.
- `AvatarSyncService` listens to connectivity changes and starts pending profile photo uploads when the device becomes online.
- `ProfileViewModel` subscribes to avatar synchronization updates to reflect upload progress and results in the profile interface.
Stream subscriptions are managed by their respective components and canceled when no longer needed.

3. Asynchronous I/O with `Async`/`Await`

The new features use Future, async, and await for operations that involve waiting for network responses, local database access, file operations, and synchronization.

Examples include:
- Loading activities and calculating comparisons through `ActivityComparisonService`.
- Reading and updating locally persisted enrollment records through `JoinedActivitiesRepository`.
- Processing pending `JOIN`/`LEAVE` actions through `PendingActionsSyncService`.
- Saving profile photos locally through `PhotoStorageService`.
- Uploading pending profile photos through `AvatarSyncService`.
These operations allow the application to continue handling UI interactions while asynchronous tasks are pending.

## Caching Strategies

### In-Memory Cache (RAM)

#### Friend Schedule Cache (Tomás)

**Where it was added:** In `FriendScheduleRepository.kt` (`ConcurrentHashMap` keyed by date and synchronized friend list) in Kotlin.

**Why it was chosen (Rationale):** Toggling friend selection chips or switching back between previously loaded dates should allow the shared matrix to be recomputed without repeating network requests.

**Implementation Details (Kotlin):** `ApiFriendScheduleRepository` stores fetched friend schedules and personal free slots inside thread-safe `ConcurrentHashMap` structures indexed by ISO date (`yyyy-MM-dd`), alongside a synchronized `cachedFriends` list.

#### Personal Agenda LRU Cache (Martin)

**Where it was added:** In `AgendaMemoryCache.kt`, `AgendaViewModel.kt`, and `PersonalAgendaScreen.kt` in Kotlin.

**Why it was chosen (Rationale):** Navigating between calendar months repeatedly requires filtering, grouping, and sorting enrollment records. Caching previously processed months avoids redundant computations while maintaining bounded memory consumption.

**Implementation Details (Kotlin):** `AgendaMemoryCache` implements a bounded Least Recently Used (LRU) cache that stores up to three processed calendar months.

* **Cache Hit:** Previously processed monthly data is reused, updating its access recency.
* **Cache Miss:** Monthly data is processed from locally available enrollment records and inserted into the cache.
* **Eviction:** When capacity is exceeded, the least recently accessed month is removed.
* **Invalidation:** Changes to enrollments, the active account, pending-enrollment visibility, or the device's time zone invalidate affected cached data to prevent stale information.

Room remains the persistent source of truth, while the LRU cache provides temporary access to processed calendar data in RAM.

Cache hits, misses, evictions, and invalidations were verified through automated tests and manual Logcat inspection.

**Related Issue:** [#51](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/51).

### Image Cache (RAM & Disk)

#### Offline Activity Thumbnail Caching (Martin)

**Where it was added:** In `ActivityThumbnailPrefetcher.kt`, `App.kt`, `MainActivity.kt`, and `MyActivitiesScreen.kt` in Kotlin.

**Why it was chosen (Rationale):** Students should be able to recognize previously loaded activities through their photographs even when internet connectivity is unavailable. Caching thumbnails also reduces redundant network requests and improves loading responsiveness.

**Implementation Details (Kotlin):** `ActivityThumbnailPrefetcher` proactively loads remote activity thumbnails using Coil and bounded coroutine concurrency, allowing up to three simultaneous image requests.

The prefetcher and `MyActivitiesScreen` reuse Coil's shared image cache. Previously downloaded thumbnails can therefore be retrieved from disk without requiring an active internet connection, provided they remain cached. Missing images degrade gracefully to placeholders.

**Related Issue:** [#48](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/48).

#### Activity Creation Photo Preview Cache (Martin)

**Where it was added:** In `ActivityPhotoPreview.kt`, `CreateActivityStep1Activity.kt`, and `CreateActivityStep3Activity.kt` in Kotlin.

**Why it was chosen (Rationale):** During activity creation, the same photograph is displayed across multiple steps. Repeatedly decoding the original image introduces unnecessary CPU work and memory allocations.

**Implementation Details (Kotlin):** `ActivityPhotoPreview` centralizes photo preview loading through Coil, using consistent preview dimensions and cache keys across Steps 1 and 3 of the activity creation flow.

* **Initial Load:** The photograph is loaded from local disk and its decoded preview is stored in Coil's memory cache.
* **Cache Reuse:** Step 3 retrieves the previously decoded preview from memory instead of decoding the original file again.
* **Photo Replacement:** Replacing the photograph displays the new image without reusing stale cached content.
* **Offline Availability:** Photographs are stored locally, allowing previews to function without network connectivity.

Manual verification in Logcat confirmed `DISK` as the initial image source in Step 1 and `MEMORY_CACHE` as the image source in Step 3, for both the original and replacement photographs.

The implementation was also verified through automated instrumentation tests in `ActivityPhotoPreviewTest.kt`.

**Related Issue:** [#57](https://github.com/ISIS3510-202620-Team41/Kotlin-main/issues/57).

### HTTP Network Cache

**Where it was added:** In `ApiClient.kt` (OkHttp 10 MB disk cache and `cacheInterceptor`) for `/api/friends`, `/api/friends/schedules`, `/api/schedules/me/gaps`, and `/api/deals` (`DealController`, `Cache-Control: public, max-age=300`) in Kotlin.

**Why it was chosen (Rationale):** Persisting GET API payloads on disk saves mobile data during repeated queries and allows previously fetched friend schedules, personal free slots, and campus deals to remain accessible across connectivity drops (`only-if-cached, max-stale=86400`), provided valid cached responses are available.

**Implementation Details (Kotlin):** Reuses the centralized 10 MB OkHttp disk cache and offline interceptor in `ApiClient.kt` so previously fetched friend schedules, personal free slots, and campus deals can remain accessible across connectivity drops.

### Flutter Cache Implementation

#### Activity Comparison Result Cache

**Where it was added:** In `ActivityComparisonCache.dart`, integrated through `ActivityComparisonService.dart` and `ActivityComparisonViewModel.dart`.

**Why it was chosen (Rationale):** Comparing multiple activities involves normalizing data, evaluating several criteria, calculating weighted scores, and generating rankings. Repeating these calculations for the same activities and comparison configuration would introduce unnecessary processing. Caching valid results improves responsiveness and allows previously calculated comparisons to remain available offline.

**Implementation Details (Flutter):**

`ActivityComparisonCache` stores comparison results using a bounded cache with the following policies:

- **Cache Capacity:** Stores up to 20 comparison entries.
- **Expiration:** Entries remain valid for 30 minutes.
- **Maximum Stale Age:** Previously cached results can remain available for up to 7 days, allowing offline usage when fresh results are unavailable.
- **Cache Keys:** Keys consider activity IDs, selected criteria, comparison weights, preferences, and reference location to prevent reusing results from incompatible configurations.
- **Cache Reuse:** When a valid entry exists, the comparison service reuses its previously calculated result instead of repeating the scoring process.
- **Offline Availability:** Previously calculated results can be displayed without an internet connection, with stale information identified when applicable.
- **Refresh and Invalidation:** Changes in relevant data trigger the appropriate refresh instead of silently reusing incompatible results.

The cache is integrated with `StorageCapacityService` so optional persistence can respect available storage.

---

#### Activity Memory Cache

**Where it was added:** In `ActivityMemoryCache`, integrated with the activity data and storage management infrastructure.

**Why it was chosen (Rationale):** Repeated access to recently retrieved activities should avoid unnecessary data retrieval and processing. However, keeping every activity in memory indefinitely could increase RAM consumption. A bounded cache provides faster access while controlling memory usage.

**Implementation Details (Flutter):**

`ActivityMemoryCache` maintains a bounded in-memory cache using a Least Recently Used (LRU) policy.

- **Cache Hit:** Recently accessed activity data can be reused directly from memory.
- **Cache Miss:** Activity data is obtained through the underlying data-access flow and can subsequently be cached.
- **Eviction:** The LRU policy limits memory consumption by removing entries according to their access recency when capacity is exceeded.
- **Storage Independence:** Since this cache resides in RAM, it does not require a physical storage capacity check. Its memory limit is managed independently.

---

#### Activity Image Cache

**Where it was added:** In `ActivityImageCacheService` and `ActivityImageCache`, integrated with the storage capacity management infrastructure.

**Why it was chosen (Rationale):** Activity images are optional resources that improve the visual experience but should not compromise the application's primary functionality when storage is insufficient. Managing image caching separately allows previously retrieved images to be reused while controlling disk consumption.

**Implementation Details (Flutter):**

The activity image cache provides local image storage and retrieval through `ActivityImageCacheService` and `ActivityImageCache`.

- **Image Retrieval:** Previously stored activity images can be reused instead of downloading the same resources repeatedly.
- **Local Storage:** Images are maintained in the local cache to support subsequent access.
- **Capacity Awareness:** Before optional cache writes, the storage management infrastructure checks whether sufficient capacity is available.
- **Optional Persistence:** When storage is insufficient, an optional image cache write can be skipped without preventing the primary application operation.
- **Cleanup:** Image cache storage participates in the storage cleanup strategy, allowing optional cached resources to be managed without deleting essential application data.

---

#### HTTP Response Disk Cache

**Where it was added:** In `HttpCacheService` and `CapacityAwareCacheStore`, integrated with the HTTP client and storage capacity management infrastructure.

**Why it was chosen (Rationale):** Repeated GET requests can retrieve information that has already been downloaded. Persisting eligible HTTP responses locally reduces unnecessary network transfers and allows previously cached responses to remain useful when connectivity is unavailable, depending on the configured cache policy.

**Implementation Details (Flutter):**

`HttpCacheService` manages HTTP response caching, while `CapacityAwareCacheStore` applies storage-aware persistence rules.

- **Response Reuse:** Eligible HTTP responses can be retrieved from the local disk cache rather than requiring another network request.
- **Disk Persistence:** Cached responses are stored locally for subsequent requests.
- **Capacity Checks:** Optional cache writes consider available storage before persisting response data.
- **Write Failure Handling:** Errors during optional HTTP cache persistence are handled without interrupting the primary HTTP request.
- **Cleanup:** The cache participates in the storage cleanup infrastructure so cached responses can be removed when necessary.
- **Storage Safety:** Failures from the storage provider are handled and classified instead of being silently ignored.

---

### Storage-Aware Cache Eviction

**Where it was added:** In `StorageCapacityService`, `StorageCleanupService`, and `StorageWriteError`, integrated with `LocalDatabaseFacade`, `LocalDatabaseService`, `ActivityLocalRepository`, `ActivityComparisonCache`, `ActivityImageCacheService`, and `HttpCacheService`.

**Why it was chosen (Rationale):** Multiple caches and local persistence mechanisms share the device's available storage. Without coordinated capacity management, optional cache writes could fail unexpectedly or interfere with essential application data. A centralized strategy allows the application to manage storage pressure while preserving information required for normal operation.

**Implementation Details (Flutter):**

- **Capacity Monitoring:** `StorageCapacityService` checks available device storage using supported platform APIs.
- **Safety Threshold:** A configurable minimum capacity and safety margin determine whether optional persistence should proceed.
- **Controlled Cleanup:** `StorageCleanupService` executes cleanup operations and checks storage capacity again.
- **Optional Cache Eviction:** Non-essential cached data can be removed or its persistence skipped when storage is insufficient.
- **Essential Data Protection:** Pending actions, joined activity relationships, locally created activities, and other essential records are preserved during cleanup.
- **Error Classification:** `StorageWriteError` makes persistence failures observable and distinguishes storage-related problems.
- **Graceful Degradation:** A failed optional cache write must not prevent the primary application operation from completing.

The activity SQLite cache cleanup also uses `clearOptionalCache`, ensuring that essential activities and pending operations are excluded from eviction.

#### Profile Photo Local Cache & Offline Avatar Retrieval (Profile)

**Where it was added:** In the Flutter profile implementation, using the profile photo storage and retrieval services integrated with `ProfileViewModel` and the profile screens.

**Why it was chosen (Rationale):** Profile photos should remain accessible without requiring an active internet connection. Downloading the same avatar repeatedly also introduces unnecessary network requests and loading delays. Keeping a local copy allows the application to reuse previously downloaded images and display the profile immediately.

**Implementation Details (Flutter):**

The profile photo implementation maintains a local copy of the user's avatar and reuses it when loading the profile.

- **Initial Retrieval:** When the profile photo is requested, the application checks whether a locally stored image is available.
- **Cache Reuse:** If a local copy exists, it can be displayed without downloading the image again.
- **Remote Download:** When a local copy is unavailable or needs updating, the application retrieves the image from its remote source.
- **Local Persistence:** The downloaded image is stored locally so it remains available for subsequent profile sessions.
- **Offline Availability:** Previously downloaded profile photos remain accessible when the device has no internet connection.
- **Photo Updates:** When the user changes their profile photo, the local image is updated so the interface can display the new avatar without waiting for another download.
- **Storage Management:** Local image persistence is handled separately from temporary activity image caching.

This strategy reduces repeated network requests and provides a more reliable profile experience under intermittent connectivity.


## Ethics Video

As GitHub has a strict policy when uploading files larger than 10 MB to a wiki page, we decided to upload the video to YouTube to allow the evaluators to review the video easily. However, we also provide a download link to prove this video was not modified after the deadline:

- [See Ethics Video in YouTube](https://youtu.be/xZyo4E4CTIU)
- [Download Video](https://raw.githubusercontent.com/ISIS3510-202620-Team41/ISIS3510-202620-Team41-WIKI/main/EthicsVideo4-Team41%20Compressed.mp4)
