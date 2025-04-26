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
| 17 | Write / Reply to a review |  |
| 18 | View the alerts of saved restaurants |  |
| 19 | View and vote an alter of a saved restaurant |  |
| 20 | Report a review |  |
| 21 | Receive notifications | Answers type 2 questions - BQ 7<br>Context aware - Contextual Notifications |

# 2. Business questions (BQs)

| #  | Question | Type | Justification | When it was implemented? | Who implemented it? |
|----|----------|------|--------------|---------------------------|---------------------|
| 1  | How much time does it take on average for the app to display the recommended restaurants to users? | 1 | This question focuses on app performance and response time, which is essential for improving user experience but does not depend on user behavior. | Sprint 2 | Daniel Diaz |
| 2  | What is the average load time of the restaurant details screen? | 1 | Measuring response time allows for backend optimizations, ensuring search filters function smoothly. | Sprint 2 | Elkin Cuello |
| 3  | How frequently does the app experience crashes when users navigate through restaurant listings? | 1 | Identifies performance issues to improve system stability and user satisfaction. | Sprint 2 | Carlos Díaz |
| 4  | What percentage of restaurant images fail to load properly within the app? | 1 | While primarily a performance issue, image loading also affects user experience and data-driven content display. | **Sprint 3** | **Sara Cárdenas** |
| 5  | How much time on average do users stay in the recommendations section (main screen)? | 3 | Measures user engagement and interaction with the recommendation feature, allowing optimizations for better usability. | Sprint 2 | Sara Cárdenas |
| 6  | How often do users check restaurant reviews before making a dining decision? | 2 | Analyzes user behavior to determine the influence of reviews on restaurant selection. This question is also related with the recommendations or default sorts by relevance of the reviews. | Sprint 2 | David Rojas |
| 7  | How much time is left until the user's next reservation is ready? | 2 | Measures the time remaining for the next reservation done by a user. It is useful for guiding and reminding the user of their reservation before the selected time. This can be done via a notification and later indicating the route. | **Sprint 2 and 3** | **Daniel Diaz y Carlos Díaz** |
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

# 3. Eventual Connectivity strategies

## 3.1. Design

### 3.1.1. Strategies 

#### Data caching + retrieving 

* **Offline first:** content is queried first locally, and then from internet if not available local

#### Specific Data caching + retrieving strategies

* **Cache, falling back to network:** The app always retrieves data from cache/local storage, but if there is a miss, then it asks for the data to the backend services. 

* **Generic fallback:** If the app fails to serve something from the cache and/or network it provides a generic fallback according to the type of content (image, text, functional widget, among others)

#### Data fetching 

* **Pull (on user demand):** the data is retrieved from the network with a user command.

* _**At launch time (background fetch):** the data is updated by using a background worker._

### 3.1.2. Scenarios

There is a scenario for each single point of failure (SPoF)

| ID | 01 |
|---|---|
| **Title** | Login |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  

| ID | 02 |
|---|---|
| **Title** |  |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  

| ID | 03 |
|---|---|
| **Title** | Create a reservation |
| **Event description** | The user does not have internet, and tries to reserve a table in a restaurant |
| **System response** | If the reservation is within the next 6 hours, the reservation is not done and a friendly message is shown to the user about the impossibility to reserve so at such a close time without internet.<br> Otherwise, the reservation is persisted and enqueued locally, so when the connection arrives, the system checks if the reservation is still available (nobody else has taken it). If it is still available, the reservation is done successfully. If not, the system notifies the user about the inability to reserve for that time, inviting to reserve another at another time.   |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  |

| ID | 01 |
|---|---|
| **Title** |  |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  

| ID | 01 |
|---|---|
| **Title** |  |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  

| ID | 01 |
|---|---|
| **Title** |  |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  

| ID | 01 |
|---|---|
| **Title** |  |
| **Event description** |  |
| **System response** |  |
| **Possible antipatterns** |  |
| **Caching and retrieving strategy** |  |
| **Storage type** |  |
| **Stored data type** |  


### 3.1.3. Eventual connectivity diagrams




## 3.2. Implementation

### 3.2.1. Flutter

**Check network connection:** connectivity package

### 3.2.2. Kotlin




# 4. Multi-threading / Concurrency strategies

## 4.1. Flutter



## 4.2. Kotlin



# 5. Local Storage strategies

## 4.1. Strategies

### 4.1.1. Flutter

| What is saved? | Why is it saved? | Where is it saved? |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

### 4.1.2. Kotlin

| What is saved? | Why is it saved? | Where is it saved? |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## 4.2. Implementation

### 4.2.1. Flutter



### 4.2.2. Kotlin

The code primarily uses **Kotlin Coroutines** for concurrency and multithreading.

## Key Strategies and Implementation Details

### Dispatchers
Dispatchers control which thread a coroutine runs on:

- **Dispatchers.Main**:  
  Used to interact with the UI (updating `StateFlow` in the ViewModel, launching UI-related coroutines).  
  Usage example: `withContext(Dispatchers.Main)` to switch to the main thread.

- **Dispatchers.IO**:  
  Used for blocking I/O operations (API calls with Retrofit, accessing DataStore, database operations).  
  It is the default dispatcher for `repositoryScope`.  
  Usage example: `launch(Dispatchers.IO)` or `withContext(Dispatchers.IO)`.

- **Dispatchers.Default**:  
  Used for CPU-intensive tasks (filtering, mapping, sorting large lists).  
  Usage example: `CoroutineScope(Dispatchers.Default)` for application-level scopes.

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


# 6. Caching strategies

## 6.1. Strategies

### 6.1.1. Flutter

#### Type of cache

* **Temporal:** 

* **Permanent:** 

#### Data structures and their data types



### 6.1.2. Kotlin



## 6.2. Implementation

### 6.2.1. Flutter

* **Offline caching (Cache Manager):** flutter_cache_manager

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package

### 6.2.2. Kotlin



# 7. Ethics Video

The video is found in the S3 folder of this repository

[Link video](https://github.com/ISIS3510-Moviles/.github/blob/main/S3/Ethical%20reflection%20-%20Sprint%203.mp4)

[Link Canvas Video](https://www.canva.com/design/DAGlq-zOzQU/ocU1u_kkz5-mQaSwWBu4sA/edit?utm_content=DAGlq-zOzQU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 8. Invitation to the app

Firebase APK for Flutter [EMPTY LINK]()

Firebase APK for Kotlin [EMPTY LINK]()

# 9. Contribution Report

> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- a

- Record ethics video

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

- a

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

- a

- Record ethics video
