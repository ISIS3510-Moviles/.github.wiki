# Sprint 3

# 1. Implemented Features (IF)

## 1.1. List of Special features

a. Sensors

b. Answers type 2 questions

c. Context aware

d. Smart features

e. Authentication

f. External services

## 1.2. Features

| ID | Feature | Special feature |
|---|---|---|
| 01 | Log in with Google | Authentication |
| 02 | View User Profile |  |
| 03 | Edit User Profile |  |
| 04 | View saved restaurants |  |
| 05 | View the detail of a food product |  |
| 06 | View home page (search bar, food categories, restaurant recommendations) | Smart feature - Personalized recommendations |
| 07 | Seach food items |  |
| 08 | Search restaurants |  |
| 09 | Apply filters (food and preferences) |  |
| 10 | View the food items of a category |  |
| 11 | View the restaurants of a category |  |
| 12 | View the general information of a restaurant | Sensors - GPS<br>Answers type 2 questions - BQ 22<br>Context aware - Location |
| 13 | View the food items of a restaurant |  |
| 14 | Book a restaurant's table or spot |  |
| 15 | View the restaurant's location with Google Maps and route indications | Sensors - GPS<br>External services - Google Maps |
| 16 | View the reviews of a restaurant |  |
| 17 | Write a review |  |
| 18 | View the alerts of saved restaurants |  |
| 19 | View and vote an alert of a saved restaurant |  |
| 20 | Report a review |  |
| 21 | Receive notifications | Answers type 2 questions - BQ 7<br>Context aware - Contextual Notifications |

# 2. Business questions (BQs)

| #  | Question | Type | Justification | When it was implemented? | Who implemented it? |
|----|----------|------|--------------|---------------------------|---------------------|
| 1  | How much time does it take on average for the app to display the recommended restaurants to users? | 1 | This question focuses on app performance and response time, which is essential for improving user experience but does not depend on user behavior. | Sprint 2 | Daniel Diaz |
| 2  | Which are users' favorite ingredients? | 2 | Knowing which ingredients users prefer allows you to prioritize filtering in the application using these ingredients, improving the user experience. | Sprint 2 | Elkin Cuello |
| 3  | How frequently does the app experience crashes when users navigate through restaurant listings? | 1 | Identifies performance issues to improve system stability and user satisfaction. | Sprint 2 | Carlos Díaz |
| 4  | What percentage of restaurant images fail to load properly within the app? | 1 | While primarily a performance issue, image loading also affects user experience and data-driven content display. | **Sprint 3** | **Sara Cárdenas** |
| 5  | How much time on average do users stay in the recommendations section (main screen)? | 3 | Measures user engagement and interaction with the recommendation feature, allowing optimizations for better usability. | Sprint 2 | Sara Cárdenas |
| 6  | How often do users check restaurant reviews before making a dining decision? | 2 | Analyzes user behavior to determine the influence of reviews on restaurant selection. This question is also related with the recommendations or default sorts by relevance of the reviews. | Sprint 2 | David Rojas |
| 7  | How much time is left until the user's next reservation is ready? | 2 | Measures the time remaining for the next reservation done by a user. It is useful for guiding and reminding the user of their reservation before the selected time. This can be done via a notification and later indicating the route. | **Sprint 2 and 3** | **Wilmer Arévalo y Carlos Díaz** |
| 8  | What is the abandonment rate of a restaurant's details screen after applying search filters? | 2/3 | Evaluates user behavior and identifies potential usability issues, such as ineffective filtering or poor restaurant descriptions. |  |  |
| 9 | Which core functionalities are being used on average less than five times per week across the entire user base? | 3 | Identifies underutilized features that may need improvement, removal, or replacement. |  |  |
| 10  | What percentage of users apply filters when searching for restaurants? | 3 | Helps refine search functionalities and improve discoverability based on user preferences. | **Sprint 3** |  **Daniel Diaz** |
| 11  | How often each dietary filter (e.g., vegan, gluten-free, nut-free) is used? | 3/2 | It helps adding, removing and updating the dietary filters offered in the app functionality. It also helps to adapt these filters to improve user experience and the fulfilment of their needs | Sprint 2 | Wilmer Arévalo |
| 12 | How often do users utilize the reservation feature? | 3 | It helps to take action by updating or removing the functionality according to the user preferences materialized in the overall user interaction | **Sprint 3** | **David Rojas** |
| 13 | How often do users press on personalized restaurant recommendations compared to general search components? | 3/2 | Evaluates the effectiveness and preference of personalized content features in enhancing user experience. It is closely related with the recommendation features. |  |  |
| 14 | Which are the most visited restaurants? | 4 | Provides business insights for vendors, helping campus planners and restaurant owners make informed decisions. | **Sprint 3** | **Wilmer Arévalo** |
| 15 | How does restaurant popularity fluctuate throughout the week? | 4 | Helps businesses and campus planners adapt to the users behaviors and preferences throughout the week, and evaluate the influence of promotions on specific days. |  |  |
| 16 | Which are the peak dining hours? | 4 | Helps businesses and campus planners optimize staffing, opening hours and promotions based on traffic patterns. |  |  |
| 17 | What percentage of users rely on real-time community updates before making a dining decision? | 4 | Measures user behavior while also providing business insights about how important real-time updates are in driving restaurant visits. | **Sprint 3** | **Elkin Cuello** |
| 18 | How does the frequency of user-generated reviews correlate with restaurant popularity trends? | 4/2 | Combines user interaction data and business insights to determine if an increase in reviews translates into higher traffic for certain restaurants. It is helpful to recommend popular restaurants to the users based on this metric. |  |  |
| 19 | What types of cuisine receive the highest ratings from users? | 4/2 | Identifies demand trends to improve food variety and vendor offerings. The ratings are correlated with user satisfaction, and these cuisines can be recommended in a higher degree to improve user experience. |  |  |
| 20 | Which in-app restaurant discovery method (e.g., search, recommendations, proximity) leads to the most reservations? | 2/3/4 | Assess user behavior with different discovery tools, as well as overall business impact on restaurant reservations. It is also useful to identify the relevance of the offered discovery functionalities in order to make changes that improve user experience. |  |  |
| 21 | How do restaurant ratings correlate with waiting times during peak hours? | 2/3/4 | Helps improve user experience, assess the usefulness of waiting time functionalities according to the users, and provides data-driven insights for restaurant operations. |  |  |
| 22 | How far away are the restaurants of the user's area? | 2 | Helps improve user experience, because the app can prioritize the restaurants that are closer and that are highly recommendable to the user, so it helps the user deciding. It is also useful for having filter such as 'Near to you' | Sprint 2 | Carlos Díaz and Sara Cárdenas |
| 23  | What is the number of cancelled reservations per day of the week? | 3/4 | This metric provides clearer insights into user behavior patterns across the week. It helps identify specific days with higher cancellation rates, which can inform staffing, pricing strategies, or UX improvements. It can also guide the development of features like more flexible cancellation policies on certain days. | **Sprint 3** | **Carlos Díaz** | 
| 24  | Who are the top 5 vendors adding the most products to their restaurant profiles each month? | 4 | This question collects data to identify the most active vendors in terms of product uploads. It helps detect highly engaged partners, inform reward programs, and prioritize support or promotions for top contributors. | **Sprint 4** | **Carlos Díaz** |  
 

# 3. Eventual Connectivity strategies

> [!NOTE]  
> This section is separated by platform, because the scenarios and strategies are almost the same because there is a shared rationale consented by the whole team, but the implementation is different enough.

## 3.1. Design

## 3.1.1. Flutter

### 3.1.1.1. Strategies 

#### Data caching + retrieving 

* **Offline first:** content is queried first locally, and then from internet if not available locallly

This strategy is implemented for almost all the app. This is done to comply with minimizing backend connections, delays and computational mobile power. This also aligns with the philosophy of almost all OS (Android in special for our Flutter team), which prefer accessing cache rather than prioritizing online connections. Another rationale to support this decision is that our main data entities (restaurants, products and tags) do not change frequently nor in a massive scale.

* **Online first:** content is queried first from internet,
and then from local cache if not available via internet

This is only done for a few functionalities that strongly depend on the state of the user, the restaurant and other connected users. This strategy is used in reservations and alerts. 

For the first entity, the rationale behind this is that the user needs to reserve a table, which involves backend validation for the restaurant and other users states, because the time must be available in order to allow a reservation. Also, those reservations should be as up-to-date as possible because of their changing nature.

For the second aforementioned entity, the notifications should also be as up-to-date as possible, because these alerts are related not only to user actions such as reservations, but with restaurant updates too. The alerts are also backend dependent enough, so those connections are prioritized over accessing cached alerts.

#### Specific Data caching + retrieving strategies

* **Cache, falling back to network:** This is an **offline-first** implementation, and more specifically the most used one of that type. 

The app always retrieves data from cache/local storage, but if there is a miss, then it asks for the data to the backend services.

This ensures that the app loads faster, conserves battery and mobile data, and maintains a seamless user experience even in areas with weak or unstable internet connections. It is particularly effective because most of our data (restaurants, products, and tags) do not change frequently.

* **Network, falling back to cache:** This is an **Online first** implementation. 

The app is provided with the most up-to-date content, but in the case of offline scenarios it provides an older cached version

This strategy is crucial for time-sensitive data such as reservations and alerts, where relying solely on potentially outdated cache could lead to inconsistencies, booking conflicts, or missed important updates. Prioritizing the network ensures data integrity and reliability for these critical functionalities.

* **Generic fallback:** If the app fails to serve something from the cache and/or network it provides a generic fallback according to the type of content (image, text, functional widget, among others).

This guarantees that the app remains functional and visually coherent even when neither the cache nor the network can supply the requested data. It is important for maintaining a consistent user experience and avoiding crashes or broken UI components, especially under poor network conditions or unexpected backend errors

#### Data fetching 

* **At launch time (background fetch):** the data is updated by using a background worker.

This allows the app to pre-load and refresh essential data before the user even starts interacting with the interface, resulting in a faster, smoother experience. It also helps ensure that cached data is not excessively stale when the app is first opened, balancing responsiveness with up-to-date information without requiring manual user actions.

* **Expiration policy:** Every some specific minutes (60 minutes) data is invalidated and updated. However, our expiration policy is only defined by the developers, not the users. 

This approach ensures consistency in the freshness of the data across all users, aligning with business requirements and operational constraints. A 60-minute expiration window was chosen because the main entities (restaurants, products, and tags) have moderate change rates, and this interval maintains a good balance between minimizing backend load and ensuring reasonably current content in the app.

Additionally, this expiration policy complements the Least Recently Used (LRU) cache strategy implemented for restaurants and products, where items are evicted both by recency of use and by time expiration. The time-based invalidation ensures that even frequently accessed entities do not persist indefinitely in the cache, maintaining data relevance while optimizing memory usage and device performance.

### 3.1.1.2. Scenarios

There is a scenario for each single point of failure (SPoF)

| ID | F-01 |
|---|---|
| **Title** | Log-in |
| **Event description** | An user tries to login without internet connection |
| **System response** | If the user has authenticated before, it fetches that cached information to allow the login.<br>Otherwise, the app shows a user-friendly messsages that indicates that log-in is not possible without internet, and retry later |
| **Possible antipatterns** | 1.1. Completely Blocked, 2. Stuck Progress Notification, 3. Non-informative message, 4.3. Lost Functionality, 7. Unavailable Functionality after Connection Recovery |
| **Caching and retrieving strategy** | Online first: Network falling back to cache |
| **Storage type** | Shared preferences |
| **Stored data type** |  Key-value <string, string>  |

| ID | F-02 |
|---|---|
| **Title** | View and interact with the home screen |
| **Event description** | An user tries to see the home screen without internet connection |
| **System response** | The system retrieves the list of restaurants with the LRU cache and their images with the respective image cache.<br>If the user tries to use the filters, they are retrieved from shared preferences, so the user sees the last filters that they used.<br>If the selected filters are changed by the user, the list of restaurants is regenerated by making complex queries locally with Isar |
| **Possible antipatterns** | 1. Blocked Application, 2. Stuck Progress Notification, 3. Non-informative message, 4.3. Lost Functionality, 4.5. Lost Text, 5.4. Nonexistent notification of problem when performing an action  |
| **Caching and retrieving strategy** | Offline first: Cache, falling back to network |
| **Storage type** | LRU cache, image cache, Shared preferences and Isar database |
| **Stored data type** |  `List <Restaurant>`, image bytes, <string, boolean> and `List <Restaurant>` respectively  |

| ID | F-03 |
|---|---|
| **Title** | View a product |
| **Event description** | An user has no internet connection. Sees the (cached) list of products of a restaurant and selects a product |
| **System response** | The system retrieves the detail of a product from cache and displays it |
| **Possible antipatterns** | 3.1. Generic message, 3.2. Message with Exception Trace, 4.5. Lost Text, 4.4. Blank Image |
| **Caching and retrieving strategy** | Offline first: Cache, falling back to network |
| **Storage type** | LRU cache |
| **Stored data type** |  Stored as `List<Product>`, delivered as Object (Product)  |

| ID | F-04 |
|---|---|
| **Title** | Create a reservation |
| **Event description** | The user does not have internet, and tries to reserve a table in a restaurant |
| **System response** | If the reservation is within the next 6 hours, the reservation is not done and a friendly message is shown to the user about the impossibility to reserve so at such a close time without internet.<br> Otherwise, the reservation is persisted and enqueued locally, so when the connection arrives, the system checks if the reservation is still available (nobody else has taken it).<br>If it is still available, the reservation is done successfully. If not, the system notifies the user about the inability to reserve for that time, inviting to reserve another at another time.   |
| **Possible antipatterns** | 4.6. User Content, 5.3. Nonexistent notification for an action performed successfully |
| **Caching and retrieving strategy** | Online first: Network falling back to cache |
| **Storage type** | Hive database (key-value) |
| **Stored data type** | Sent as Object (Reservation), stored as `<string, List<Reservation>>` |

| ID | F-05 |
|---|---|
| **Title** | See the alerts |
| **Event description** | The user does not have internet connection, but tries to see the alerts (in-app notifications) |
| **System response** | The app shows the cached alerts |
| **Possible antipatterns** | 3.1. Generic message, 3.2. Message with Exception Trace, 3.3. Inconsistent Message, 4.3. Lost Functionality, 4.5. Lost Text, 4.6. User Content |
| **Caching and retrieving strategy** | Online first: Network falling back to cache |
| **Storage type** | Hive database (key-value) |
| **Stored data type** |  Stored and retrieved as `<Date, List<Alert>>` |

### 3.1.1.3. Eventual connectivity diagrams

These diagrams for the strategies were provided by the course. They are from this [Mural](https://app.mural.co/t/santiagosworkspace0666/m/santiagosworkspace0666/1648957768521/1a26122ee0edc058490e2e39e210d29199dcf40b)  and these [slides](https://bloqueneon.uniandes.edu.co/d2l/le/lessons/334343/topics/2377208)

* **Cache, falling back to network:**

![image](https://github.com/user-attachments/assets/74980cd8-2da7-4802-a0f6-26ed4f428270)

* **Network, falling back to cache:**

![image](https://github.com/user-attachments/assets/175ea975-6f41-42ad-802c-405f47a838d0)

* **Generic fallback:**

![image](https://github.com/user-attachments/assets/0e862d90-6888-43cf-9422-4f6baaa0ba5f)

* **General eventual connectivity diagram with the scenarios:** [Link](https://github.com/user-attachments/assets/ca54b9a6-8674-45f1-a146-1be075819b60)

![Diagrams - Mobile App Development - Eventual connection](https://github.com/user-attachments/assets/ca54b9a6-8674-45f1-a146-1be075819b60)

## 3.1.2. Kotlin

### 3.1.2.2. Scenarios

| ID | K-01 |
|---|---|
| **Title** | Manage Reviews (Create, View, Sync) |
| **Event description** | User views reviews, creates a review (potentially offline), goes offline/online. |
| **System response** | **Viewing:** Reviews are fetched from the in-memory cache immediately. A background task attempts to fetch the latest reviews from the remote API and updates the cache. The UI displays a combination of cached reviews and any reviews pending synchronization.<br>**Creating (Offline):** The review is added to an in-memory pending queue and immediately added to the in-memory cache. The UI updates to show the new review. The remote API call fails.<br>**Creating (Online):** The review is sent to the remote API. If successful, the in-memory cache is updated with the remote version. The UI updates if the remote version has different data (e.g., a real ID).<br>**Going Online:** The system attempts to send all reviews in the pending queue to the remote API. Successfully synced reviews are removed from the queue and the in-memory cache is updated with the remote version. The UI updates reactively as the cache changes. |
| **Possible antipatterns** | Unbounded in-memory cache size. Potential for temporary inconsistencies if local and remote versions coexist briefly before cache update. Complexity in handling updates/deletions offline (not implemented). |
| **Caching and retrieving strategy** | Cache-first with background network synchronization and offline write queue. Data is read from cache, updated from network in background (read-through/cache-aside), and offline writes are queued for later synchronization (write-behind). |
| **Storage type** | In-memory. |
| **Stored data type** | `CommentDomain` objects. |


| ID | K-02 |
|---|---|
| **Title** | Manage alerts under intermittent connectivity |
| **Event description** | A user attempts to create a new alert while the device momentarily loses its network connection, preventing the request from reaching the server. |
| **System response** | 1. The app immediately informs the user that the connection was lost.<br>2. Using the restaurant information already cached on the device, the UI continues to behave as if it were online, allowing the user to finish composing the alert.<br>3. Instead of sending the alert to the backend, the app saves it in a local RealmDB queue.<br>4. When connectivity returns, the user receives a push notification indicating that alerts can now be published.<br>5. Upon re-entering the alert form, the last unsent alert is pre-populated. The user can also open a list of all offline-created alerts to publish, edit, or delete them. |
| **Possible antipatterns** | • Silent failure if the notification is missed<br>• Stale local data (restaurants) if cache is never refreshed<br>• Lost-update conflict if the same alert is edited on multiple devices before sync<br>• Over-notification or notification fatigue |
| **Caching and retrieving strategy** | Offline-first: cache, falling back to network |
| **Storage type** | Local mobile database (RealmDB) |
| **Stored data type** | Structured alert objects (JSON / Realm models) and cached restaurant metadata |

| ID | K-03 |
|---|---|
| **Title** | Cancel Reservation (Offline Support) |
| **Event description** | User attempts to cancel a reservation. Internet connection may drop during the operation. |
| **System response** | **Cancelling (Online):** The cancellation request is sent to the remote API. If successful, the in-memory cache is updated to reflect the canceled status. The UI updates accordingly.<br>**Cancelling (Offline):** The app detects no internet connection, informs the user that the cancellation will be saved and synced later. The cancellation request is added to an in-memory pending queue and immediately reflected in the local cache (marking the reservation as "pending cancellation"). The UI updates to show the reservation is in pending state.<br>**Going Online:** The system processes all pending cancellations in the queue, sending them to the remote API. Successfully processed cancellations update the local cache to "canceled" status and remove the entry from the pending queue. UI updates reactively based on cache changes. |
| **Possible antipatterns** | Growing pending queue if user remains offline for a long time. Risk of conflicts if the reservation is modified remotely before the cancellation is synced. Complexity in rollback if sync fails permanently. |
| **Caching and retrieving strategy** | Cache-first with offline action queue. Data is read from cache and modified locally, with queued network synchronization (write-behind pattern). |
| **Storage type** | In-memory. |
| **Stored data type** | `ReservationDomain` objects with cancellation status flags. |


| ID | K-04 |
|---|---|
| **Title** | Graceful Navigation with Intermittent Connectivity |
| **Event description** | The user tries to move through the app but suddenly loses Internet access, so fresh data cannot be fetched from the backend. |
| **System response** | When a connection is available the app fetches the required information and saves a copy in SharedPreferences. If a connectivity loss is detected, the app skips any network request that would raise an error and seamlessly serves the previously cached content instead. The cache is refreshed on every successful request and immediately after the connection is restored, ensuring the user always sees the most up-to-date data possible. |
| **Possible antipatterns** | • Relying on SharedPreferences for large datasets (may hit size limits, slow key–value lookups).<br>• No explicit cache-invalidation or versioning → risk of stale data.<br>• Assuming synchronous disk I/O on the main thread → potential ANRs.<br>• Tight coupling between networking and UI layers, hindering testability. |
| **Caching and retrieving strategy** | Online first (Network falling back to cache) |
| **Storage type** | Android SharedPreferences |
| **Stored data type** | Serialized JSON strings representing screen data, user preferences, and lightweight domain objects |


## 3.2. Implementation

### 3.2.1. Flutter

* **Check network connection:** connectivity package

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

### 3.2.2. Kotlin

# Data Consistency and Storage Strategy

The application employs an **eventual consistency model**, ensuring that data becomes consistent between local and remote sources over time, especially under intermittent network conditions.

---

## Connectivity Monitoring

- Uses `ConnectivityManager` to track network status.
- Exposes connectivity as an `isOnline` `Flow`, allowing ViewModels and Repositories to react to changes.

---

## Local Storage as Source of Truth

- **Room Database**:  
  Used for persistent storage of critical data (e.g., Reservations).  
  Exposes data as `Flows`, acting as the main local source of truth.

- **DataStore Preferences**:  
  Stores session data (`UserDomain`).  
  Acts as the source of truth for user authentication state across sessions. Also, it saves some restaurants, products and ingredients information

- **In-Memory Caches** (`InMemoryAlertCache`, `InMemoryReviewCache`):  
  Store frequently accessed data (e.g., Alerts, Reviews) in RAM using `ArrayMap` and `HashMap`.  
  Expose data via `StateFlow<List<DomainModel>>`.

- **Key-Value Local Database (DataStore / Preferences-like)**:  
  Used in conjunction with the in-memory cache to persist alerts locally.  
  Ensures alert data is available across sessions, even offline.

- **RealmDB Database**:  
  Acts as a write-optimized offline queue for pending `Alerts`.  
  Persists each alert as a `RealmObject`, exposes them via `Flow<List<AlertEntity>>`, and keeps them until the send-retry logic confirms delivery.

---

## Data Reading Strategy (Cache-First / Local-First)

- Repositories serve data from the fastest local source (In-Memory Cache or Room) first via `Flow`.
- UI gets instant access to data—even offline.
- Background coroutines fetch fresh data from the API and update local sources.

---

## Data Writing Strategy

### Online (Write-Through)
- Remote API is updated directly.
- On success, local sources (Room, Cache) are updated with confirmed data.

### Offline (Write-Behind)
- Local sources are updated immediately.
- Changes are added to a **pending queue** (e.g., `_pendingReviews`).
- UI reflects the change immediately, providing instant feedback.

---

## Offline Experience

- Cached data remains visible (Room + In-Memory Cache).
- User actions (e.g., creating reviews) update local storage and are queued for later sync.
- Remote failures are handled internally, invisible to the user.

---

## Online Synchronization

- Triggered when `isOnline` emits `true`.
- **Pending Queues** are flushed to the remote API.
- On success, items are removed from the queue and caches updated.
- **Remote Data Refresh**: New data is fetched from the API.
- **Local Update**: Local sources (Room, Cache) are updated with the latest.
- UI updates automatically via observed `Flow`/`StateFlow`.

---

## Summary

The system prioritizes UX by:
- Reading from local sources first.
- Writing locally before syncing remotely.
- Reactively updating the UI with any local or remote change.
- Persisting key data (alerts, reservations, user sessions) across app restarts.



# 4. Multi-threading / Concurrency strategies

## 4.1. Flutter

* **Future:** This is implemented for the repositories impl, because of their simple logic and implementation that returns lists of entities. 

These operations are inherently quick and deterministic, typically involving direct data retrieval with minimal business logic, which makes the use of plain Futures appropriate. Using a simple Future also avoids unnecessary complexity and keeps the architecture lightweight when error handling or user interaction is not essential at that point.

* **Future with error handler:** Those futures make use of try-catch structures. Many of the implemented features are of this type, because it is necessary to display errors in an user-friendly way, log issues and handle errors gracefully. Some use cases are backend datasources, repositories impl, providers and authentication services. 

This approach improves the robustness of the app, particularly in asynchronous operations that depend on network requests or external services, where failures are more likely. The use of structured error handling ensures a better UX by providing fallback behaviors and informative feedback when things go wrong.

* **Future with async await:** This is implemented for the main function, the backend datasources and the general datasources. 

Using `async` and `await` enhances code readability and maintains a sequential flow of logic, which is easier to understand and maintain. It’s particularly useful for startup procedures and service initialization in the main function, where the execution order matters. In datasources, it allows asynchronous code to resemble synchronous logic, making it easier to implement and debug complex data flows.

* **Stream:** There is a stream to vigilate the position of the user for the context-aware and 'answers type 2 BQs' feature. This is done to update the distance between the user and the restaurant when the user navigates, views the restaurant list or detail. To achieve this, a StreamSubscription of dart:async is needed to update the Position (and therefore the distance) when there is a location change that exceeds five meters. 

The rationale is that streams are ideal for handling continuous flows of data like location updates, and using a threshold (e.g., 5 meters) reduces unnecessary updates, conserving battery and processing power while still delivering relevant, timely information to the user.

## 4.2. Kotlin

The code primarily uses **Kotlin Coroutines** for concurrency and multithreading.

## Key Strategies and Implementation Details

### Dispatchers
Dispatchers control which thread a coroutine runs on:

- **Dispatchers.Main**:  
  Used to interact with the UI (updating `StateFlow` in the ViewModel, launching UI-related coroutines).  
  Usage example in the application code: `withContext(Dispatchers.Main)` to switch to the main thread.

- **Dispatchers.IO**:  
  Used for blocking I/O operations (API calls with Retrofit, accessing DataStore, database operations).  
  It is the default dispatcher for `repositoryScope`.  
  Usage example in the application code: `launch(Dispatchers.IO)` or `withContext(Dispatchers.IO)`.

- **Dispatchers.Default**:  
  Used for CPU-intensive tasks (filtering, mapping, sorting large lists).  

### Coroutine Scopes
Scopes define the lifecycle of coroutines:

- **viewModelScope**:  
  Used inside ViewModels. Coroutines launched here are automatically canceled when the ViewModel is destroyed.

- **repositoryScope**:  
  A custom `CoroutineScope` (using `Dispatchers.IO` and `SupervisorJob`) in singletons (such as repositories and caches) for background tasks that live as long as the singleton exists.

- **applicationScope**:  
  An injected `CoroutineScope` (using `Dispatchers.Default` or `Dispatchers.IO` and `SupervisorJob`) for application-level singletons (like caches), for tasks that live as long as the application is active.

### Flow and StateFlow
Used to handle asynchronous, reactive data streams:

- **Flow**:  
  Represents a stream of values emitted over time. Used for dynamic data (e.g., reviews, online status).

- **StateFlow**:  
  A special type of `Flow` that always holds a current value. Used in ViewModels and caches to expose observable state to the UI.

#### Common Flow Operators:
- **collect**:  
  Consumes the values emitted by a Flow.

- **collectLatest**:  
  Cancels the previous collection if a new value is emitted.

- **map**:  
  Transforms the values emitted by a Flow.

- **combine**:  
  Combines values from multiple Flows.

- **stateIn**:  
  Converts a Flow into a StateFlow.

- **callbackFlow**:  
  Bridges callback-based APIs (like `ConnectivityManager.NetworkCallback`) into a Flow.

- **firstOrNull**:  
  Retrieves the first emitted value and then cancels the collection.

## Synchronization and Offline Handling

- **Mutex**:  
  Used in `CommentRepositoryImpl` to ensure that critical operations (such as synchronization and remote fetching) are not executed concurrently, avoiding race conditions.

- **Pending Queue (`_pendingReviews`)**:  
  A `MutableStateFlow` used to store reviews created offline, which are synchronized when the connection is restored (`isOnline` Flow).

- **Source Combination**:  
  `combine(cachedReviewsFlow, _pendingReviews)` is used to immediately show pending reviews alongside cached ones, even before remote synchronization occurs.

## Summary

The code uses a **Coroutine and Flow-based** approach to handle asynchronous operations (network, cache, database) on appropriate threads (`Dispatchers.IO`), update the UI on the main thread (`Dispatchers.Main`), and manage task lifecycles with different `CoroutineScopes`.  
Offline synchronization is handled by observing network status and coordinating upload/download operations using a **Mutex** and a **pending reviews queue**.

# 5. Local Storage strategies

## 4.1. Strategies

### 4.1.1. Flutter

| What is saved? | Why is it saved? | Where is it saved? |
|---|---|---|
| Restaurant list | To reduce backend calls, improve loading time, and support offline usage, especially for the frequently accessed list of restaurants. | LRU cache (with expiration and capacity limit), Isar (for offline queries, filters, pagination in Home view) |
| Restaurant detail | To allow quick access and navigation to previously viewed restaurants without repeatedly fetching from backend. | LRU cache (singleton instance specific to restaurants) |
| Product lists (menus) | To enhance performance and minimize redundant network calls when accessing commonly viewed menus. | LRU cache (singleton instance specific to products) |
| Product detail | To reduce loading time and support user navigation between related products efficiently. | LRU cache |
| Images (Restaurants, product and food tags) | To improve user experience, reduce data usage and avoid re-downloading large image assets. | `cached_network_image` package |
| Filter selection - preferences (food and dietary tags) | These are user preferences that personalize the experience and should persist across sessions. | `shared_preferences` (as key-value pairs like `<string, boolean>`) |
| User id | Required for persistent login and identifying the user for features like reviews and reservations. | `shared_preferences` (as a singleton-accessible value) |
| User detail | Stores simple attributes like name, email, and role for personalization and quick access. | `shared_preferences` (as `<string, string or integer>`) |
| Alerts | To organize alerts by date and display them without requiring complex queries. | Hive (as `<Date, List<AlertEntity>>`) |
| Restaurant reservations | To queue reservations and handle them during eventual connectivity. Also for viewing reservations in the intended view organized by date | Hive (as `<string, List<ReservationEntity>>`) and Hive (as `<Date, List<ReservationEntity>>`) |
| Restaurant reviews | To temporarily store reviews for processing in connectivity-aware workflows. | Hive (as `<string, List<ReviewEntity>>`) |

### 4.1.2. Kotlin

| What is saved?                            | Why is it saved?                                                                                  | Where is it saved?                              |
|-------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------|
| Reservation entities                      | To store information about user reservations (restaurant, date/time, number of commensals, status) for offline access and faster UI updates. | Room database (reservations table)             |
| Draft alerts                              | To temporarily save alerts composed by users before sending them, ensuring drafts aren't lost if the app closes. | RealmDB (draft_alerts table)             |
| Pending cancel reservation operations     | To persist pending reservation cancellation operations to retry them later if the app is offline. | Room database (pending_cancel_reservation_ops table) |
| User session data (UserDomain)            | To persist the currently logged-in user info (such as ID, email) for authentication/session management without re-login. | DataStore (user_session)                       |
| Cached home screen data (future extension)| (Planned) To store UI-related cached data to improve home screen loading performance.             | DataStore (home_data_cache)                    |
| Last draft alert created timestamp        | Implicitly stored via createdAt field to sort and retrieve recent drafts.                        | RealmDB (draft_alerts table)             |
| Reservation completion or cancellation status | To track whether a reservation has been completed or cancelled without requiring server calls every time. | Room database (reservations table)             |
| Local error handling for session loading  | To prevent app crashes or bugs if user data is corrupted or unreadable.                          | DataStore error fallback to emptyPreferences    |

## 4.2. Implementation

### 4.2.1. Flutter

The following tools will be explained in the next section, but were used in almost all views and pages.

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

### 4.2.2. Kotlin

#### Room Database

- **Entities:**
  - `ReservationEntity`
  - `DraftAlertEntity`
  - `PendingCancelReservationEntity`

- **DAOs:**
  - `ReservationDao`
    - Insert, get by user, get by ID, delete operations.
  - `DraftAlertDao`
    - Insert draft, fetch latest draft, fetch all drafts, delete draft.
  - `PendingCancelReservationDao`
    - Insert pending cancel operation, retrieve all, delete by reservation ID.

- **Database:**
  - `AppDatabase`
    - Central access point combining all DAOs with Room.

#### DataStore

- **UserSessionRepository:**
  - Manages serialization and persistence of the user session (`UserDomain`).
  - Safe loading and saving using Kotlin Flow and kotlinx.serialization.
  - Gracefully handles IO exceptions and JSON parsing errors.

- **HomeDataStore:**
  - **(Currently minimal)** Provides the base setup to cache home-related UI data under `home_data_cache`.


# 6. Caching strategies

## 6.1. Strategies

### 6.1.1. Flutter

#### Type of cache

* **Temporal:** Transient data that is periodically deleted by the user, the app or the operating system.

This happends for the **LRU cache**, the fast key-value database **Hive** and the faster NoSQL database called **Isar**. All these strategies are going to be discussed in the next section.

Another use case is the **image caching**  for **restaurants, products and tags**. Our app has a large amount of images, so caching them improves user experience and reduces retrieving this large assets. This is done with the **cached_network_image package**

In general terms, those databases and structures were used for **slow and moderate changing data** that is persisted to increase performance, reduce backend calls and support eventual connectivity scenarios.


* **Permanent:** The data is almost always available in the device, unless the user deletes it, the app is uninstalled or it is programmatically updated-removed.

This happens for the **shared_preferences** Flutter package, which is used for reading and writing simple key-value pairs. This wraps NSUserDefaults on iOS and SharedPreferences on Android.

This type of cache is used for the **app filters** (mostly food and dietary tags). This was decided because filters are a user preference of the form `<string, boolean>`. For example, if it is persisted `coffee: true`, the user preferes or searchs for coffee, and this information should be displayed by default when opening the filters drawer.

This type of cache is also used for **accessing the user id**, fundamental for persistent log-in and accessing some functionalities that need to identify the user (writing a review or reserving a table, for example). This was decided to store that value which is useful for a singleton class, that facilitates accessing this id in all the app components that may need it.

Additionally, it is also used for the **user detail**, that stores information such as name, email, role, among other simple attributes. For that reasons, follows the format `<string, string or integer>`. This was decided for the ease of reading of these straightforward and few attributes.

#### Local databases, data structures and their data types

* **LRU cache:** By default LRU (least-recently-used) cache has an expiration policy by the quality of being old - not recently used. Additionally, it is implemented another expiration policy of time of being saved. 

This LRU also has a capacity parameter that determines how many recent entities are going to be cached. Additionally, it has a parameter to specify the time that an entity can be in the cache, that is going to be '1 hour', because this time aligns with our business constraints and the requirements around the freshness of the data.

The proposed implementation is the creation of a singleton class which is going to be instanced twice, one time for the **restaurants** and another for the **products**. This allows accessing the same cache in all components that may want this information. 

This data structure was selected for the compatibility of storing in cache the most relevant and viewed restaraunts and products by the user, because the user can navigate them and have some preferences around them.

* **Hive:** Lightweight and blazing fast key-value database written in pure Dart. Strongly encrypted using AES-256.

Its use is very simple, but it is not well-suited for doing complex queries, such as ordering a collection. 

It is used in many components of the app for these characteristics. For example, the **alerts and notifications** follows the format `<Date, List<AlertEntity>>`, and **reservations** too with the format `<Date, List<ReservationEntity>>`. This was decided because in those widgets there is no need of complex queries, only retrieving information in a certain format that is appealing to the user (organized by date).

It will be also used for the **message queue**, that only serves to recuperate messages and traverse the queue. This queue is used for **creating reservations and reviews**, that are going to have specific and business-based handlers for eventual connectivity scenarios. The formats are `<string, List<ReservationEntity>>`and `<string, List<ReviewEntity>` respectively.

* **Isar:** Extremely fast, easy to use, and fully async NoSQL database for Flutter. 

It is object based, more fast but also more complex than Hive. It allows complex queries.

It is only used in a view that need efficient orderings, pagination and filters. That view is the **Home screen**, which displays restaurants, food tags and the filter drawer. The reason behind that is that by having offline first, those complex queries should also be supported without backend connection, that is, eventual connectivity. The format is `Collection<RestaurantEntity>`

### 6.1.2. Kotlin

The caching strategies focus on **in-memory caches** to provide fast and reactive data access, especially to support offline operations and improve UI performance.

---

#### Type of Cache

- **In-memory caches** (`InMemoryAlertCache`, `InMemoryReviewCache`).
- Data is stored directly in the device's RAM for fast access.

---

#### Data Structures and Their Data Types

- **InMemoryAlertCache**:  
  Uses `ArrayMap<String, AlertDomain>`.  
  Optimized for Android, more memory-efficient than `HashMap` with a moderate number of elements.

- **InMemoryReviewCache**:  
  Uses `HashMap<String, CommentDomain>`.  
  A standard map suitable for `String` keys and dynamic data sets.

## 6.2. Implementation

### 6.2.1. Flutter

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

### 6.2.2. Kotlin

- **Data Exposure**:  
  Caches expose a `StateFlow<List<DomainModel>>` (alerts, reviews), transforming internal maps to lists with `.map { it.values.toList() }`.  
  ViewModels observe these flows to update the UI reactively.

- **Cache Updates**:  
  Methods like `updateAlerts` and `updateReviews` replace the entire internal map with new data.

- **Source of Truth**:  
  Repositories inject the in-memory caches and treat them as the single source of truth for reading (`getComments`, `getAllComments`) and writing (`createComment`).

- **Synchronization**:  
  Background tasks (`repositoryScope` + `Dispatchers.IO`) fetch the latest data from the API (`ApiService`) and refresh the caches (`updateReviews`).

- **Offline Handling**:  
  `CommentRepositoryImpl` maintains a `_pendingReviews` `MutableStateFlow` for offline-created reviews.  
  It **combines** the cached reviews with pending reviews (`combine(cachedReviewsFlow, _pendingReviews)`) so both are visible immediately.  
  When network connectivity is restored, `syncPendingReviews` tries to upload pending reviews and updates the cache with the successful results.

---

The strategy is based on:
- Using **in-memory caches** as the reactive source of truth.
- **Immediate local updates** to caches on user actions.
- **Background synchronization** with the backend.
- **Combining** local and pending data to support offline-first behavior.


# 7. Ethics Video

The video is found in the S3 folder of this repository

[Link video](https://github.com/ISIS3510-Moviles/.github/blob/main/S3/Ethical%20reflection%20-%20Sprint%203.mp4)

[Link Canvas Video](https://www.canva.com/design/DAGlq-zOzQU/ocU1u_kkz5-mQaSwWBu4sA/edit?utm_content=DAGlq-zOzQU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 8. Invitation to the app

Firebase APK for Flutter [EMPTY LINK]()

Firebase APK for Kotlin: https://appdistribution.firebase.dev/i/f2906f761f73f6ef

# 9. Contribution Report

> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- Write about Memory management for the App report.

- Enhance and fix various Kotlin features

- Implement Eventual connectivity Strategy (ReservationsScreen)

- Implement BQ #12

- Fixed dependency injection bugs

- Write about Local Storage (Kotlin) in the wiki.

- Explained Local Storage Implementation

- Fix some UI errors and minor bugs

- Record ethics video

- Write my contribution report

## Daniel Diaz's Contributions:

- Write about Caching and Multi-threading for the App report

- Do some code fixes, creates and improvements (extended backend endpoints, Flutter features)

- Extend completely queries, GET, POST and PUT backend connections for Flutter

- Implement search bar and filters

- Implement Eventual connectivity Strategy (Futures with try catch)

- Implement reservation creation and queue for notifications with Hive

- Implement LRU cache

- Implement permanent login with local storage and log-out feature

- Implement business question #10

- Plan and distribute Flutter strategies

- Record ethics video

- Write my contribution report

## Sara Cárdenas' Contributions:

- Write about Flutter strategies

- Write about Eventual connectivity for the App report

- Extend database population and fix referential integrity

- Do some code fixes (backend entities, Flutter features and merge commits)

- Enhance user detail with Hive

- Enhance notification screen by organizing by date with Hive

- Implement Eventual connectivity Strategy (Futures with try catch)

- Implement business question #4

- Prepare the ethics video script and record my speech 

- Write my contribution report

## Elkin Cuello's Contributions:

- Fix alerts screen and user profile screen bugs

- Implement RealmDB local storage

- Implement bussiness question # 17

- Implement create reviews feature

- Fix rating stars

- Implement pull to refresh in alerts screen

- Complete the analytical dashboard

- Implement eventual conectivity in the creation of alerts

- Implement notification system and conectivity monitor

- Record ethics video

## Wilmer Arévalo's contributions:

- ⁠Write about Memory management for the App report

- ⁠Enhance and fix various Flutter features

- Do some code fixes related to iOS integration

- ⁠Implement cache for images

- Implement Eventual connectivity Strategy (Futures with try catch)

- Implement Isar database for main screen, recommendations and tags

- Enhance reservations screen by organizing by date with Hive

- Implement business question #14

- Record ethics video

- Write my contribution report

## Carlos Díaz's contributions:

- Extend backend endpoints

- Implement multithreading strategy

- Implement caching strategy for alerts

- Implement local storage strategy in homepage

- Force login to use the app

- Implement BQ #23 question functionality

- Implement eventual connectivity in some screens

- Implement basic relational database for Kotlin

- Implement save user credentials via preferences

- Fix some UI errors and minor bugs

- Record ethics video

- Write my contribution report

