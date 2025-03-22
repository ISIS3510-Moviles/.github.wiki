# 1. Business questions (BQs)

| #  | Question | Type | Justification |
|----|----------|------|--------------|
| 1  | How much time does it take on average for the app to display the recommended restaurants to users? | 1 | This question focuses on app performance and response time, which is essential for improving user experience but does not depend on user behavior. |
| 2  | What is the average load time of the restaurant details screen? | 1 | Measuring response time allows for backend optimizations, ensuring search filters function smoothly. |
| 3  | How frequently does the app experience crashes when users navigate through restaurant listings? | 1 | Identifies performance issues to improve system stability and user satisfaction. |
| 4  | What percentage of restaurant images fail to load properly within the app? | 1 | While primarily a performance issue, image loading also affects user experience and data-driven content display. |
| 5  | How much time on average do users stay in the recommendations section (main screen)? | 2 | Measures user engagement and interaction with the recommendation feature, allowing optimizations for better usability. |
| 6  | How often do users check restaurant reviews before making a dining decision? | 2 | Analyzes user behavior to determine the influence of reviews on restaurant selection. This question is also related with the recommendations or default sorts by relevance of the reviews. |
| 7  | How much time is left until the user's next reservation is ready? | 2 | Measures the time remaining for the next reservation done by a user. It is useful for guiding and reminding the user of their reservation before the selected time. This can be done via a notification and later indicating the route. |
| 8  | What is the abandonment rate of a restaurant's details screen after applying search filters? | 2/3 | Evaluates user behavior and identifies potential usability issues, such as ineffective filtering or poor restaurant descriptions. |
| 9 | Which core functionalities are being used on average less than five times per week across the entire user base? | 3 | Identifies underutilized features that may need improvement, removal, or replacement. |
| 10  | What percentage of users apply filters when searching for restaurants? | 3 | Helps refine search functionalities and improve discoverability based on user preferences. |
| 11  | How often each dietary filter (e.g., vegan, gluten-free, nut-free) is used? | 3/2 | It helps adding, removing and updating the dietary filters offered in the app functionality. It also helps to adapt these filters to improve user experience and the fulfilment of their needs |
| 12 | How often do users utilize the reservation feature? | 3 | It helps to take action by updating or removing the functionality according to the user preferences materialized in the overall user interaction |
| 13 | How often do users press on personalized restaurant recommendations compared to general search components? | 3/2 | Evaluates the effectiveness and preference of personalized content features in enhancing user experience. It is closely related with the recommendation features. |
| 14 | Which are the most visited restaurants? | 4 | Provides business insights for vendors, helping campus planners and restaurant owners make informed decisions. |
| 15 | How does restaurant popularity fluctuate throughout the week? | 4 | Helps businesses and campus planners adapt to the users behaviors and preferences throughout the week, and evaluate the influence of promotions on specific days. |
| 16 | Which are the peak dining hours? | 4 | Helps businesses and campus planners optimize staffing, opening hours and promotions based on traffic patterns. |
| 17 | What percentage of users rely on real-time community updates before making a dining decision? | 4 | Measures user behavior while also providing business insights about how important real-time updates are in driving restaurant visits. |
| 18 | How does the frequency of user-generated reviews correlate with restaurant popularity trends? | 4/2 | Combines user interaction data and business insights to determine if an increase in reviews translates into higher traffic for certain restaurants. It is helpful to recommend popular restaurants to the users based on this metric. |
| 19 | What types of cuisine receive the highest ratings from users? | 4/2 | Identifies demand trends to improve food variety and vendor offerings. The ratings are correlated with user satisfaction, and these cuisines can be recommended in a higher degree to improve user experience. |
| 20 | Which in-app restaurant discovery method (e.g., search, recommendations, proximity) leads to the most reservations? | 2/3/4 | Assess user behavior with different discovery tools, as well as overall business impact on restaurant reservations. It is also useful to identify the relevance of the offered discovery functionalities in order to make changes that improve user experience. |
| 21 | How do restaurant ratings correlate with waiting times during peak hours? | 2/3/4 | Helps improve user experience, assess the usefulness of waiting time functionalities according to the users, and provides data-driven insights for restaurant operations. |

## IDs Implemented BQs

**Kotlin:** 5, 1, 10

**Flutter:** 6, 2, 3, (14)

# 2. Analytics pipeline (AP)

# 3. Architectural design (AD)

---

## Kotlin

### a. Architecture design: Clean Architecture

This diagram illustrates the three main layers:

- Presentation: Handles the UI (Jetpack Compose screens) and ViewModels.
- Domain: Contains use cases and domain models.
- Data: Consists of repositories and data sources (such as APIs and location services).

```mermaid
graph TD
    subgraph Presentation Layer
      A[UI: Jetpack Compose e.g., HomeScreen]
      B[ViewModels: HomeViewModel, LocationViewModel]
    end
    subgraph Domain Layer
      C[Use Cases: GetRestaurantsUseCase, GetUserByIdUseCase, GetUserLocationUseCase]
      D[Domain Models: UserDomain, RestaurantDomain, etc.]
    end
    subgraph Data Layer
      E[Repositories: UserRepositoryImpl, LocationRepositoryImpl, etc.]
      F[Data Sources: Remote API, Local Storage, Location Services]
    end

    A --> B
    B --> C
    C --> E
    E --> F
```

**Rationale**

- **Separation of Concerns:** Each layer is responsible for a distinct aspect of the application. The Presentation layer focuses on the UI and user interactions; the Domain layer encapsulates business rules and use cases; and the Data layer manages external data access. This separation makes the system easier to maintain and test.

- **Flexibility & Scalability:** Changes in data sources (e.g., switching an API or adding local caching) will not affect the business logic or UI, as long as the contracts between layers remain intact.

### b. MVVM Pattern (Model-View-ViewModel)

This diagram shows how data flows within the Presentation layer using the MVVM pattern.

```mermaid
graph TD
    A[View: HomeScreen Jetpack Compose]
    B[ViewModel: HomeViewModel]
    C[Use Case: GetRestaurantsUseCase]
    D[Repository: RestaurantRepositoryImpl]

    A --> B
    B --> C
    C --> D
```

**Rationale**

- **Decoupling:** The MVVM pattern decouples the UI (View) from the business logic (ViewModel). The ViewModel exposes observable data (using StateFlow or LiveData) that the UI reacts to, ensuring a clean separation between presentation and logic.

- **Testability:** With business logic in the ViewModel and use cases, unit testing becomes easier since UI components are not tightly coupled with the logic.

### c. Dependency Injection with Hilt

This diagram shows how Hilt is used to manage dependencies across the application.

```mermaid
graph TD
    A[AppModule Hilt]
    B[HomeViewModel]
    C[Use Cases: GetRestaurantsUseCase, GetUserByIdUseCase, etc.]
    D[Repositories: UserRepositoryImpl, LocationRepositoryImpl, etc.]
    E[Remote Data Source: ApiService]
    F[Location Provider: FusedLocationProviderClient]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

**Rationale**

- **Reduced Coupling:** Hilt provides a centralized way to create and manage dependencies, which minimizes coupling between components and makes testing simpler by allowing easy substitution of dependencies.

- **Centralized Configuration:** All dependency configurations (such as network clients and repositories) are managed in one place (AppModule), enhancing maintainability and clarity.

### d. Tactic: Fallback Mechanism for Location Acquisition

In `LocationRepositoryImpl`, a fallback tactic is applied: the repository first attempts to obtain the last known location; if this value is null, it requests an immediate location update. This ensures that the application always has valid location data.

```mermaid
graph TD
    A[LocationRepositoryImpl.getCurrentLocation]
    B[Attempt to obtain last known location]
    C{Is location available?}
    D[Return last known location]
    E[Request location update]
    F[Receive updated location]
    G[Return updated location]

    A --> B
    B --> C
    C -- Yes --> D
    C -- No --> E
    E --> F
    F --> G
```

**Rationale**

- **Problem Addressed:** In mobile environments, the last known location might be unavailable due to device inactivity or network issues.

- **Solution Implemented:** The fallback mechanism ensures that if the last known location is null, the system proactively requests a new location update, enhancing the reliability of location-dependent features.

- **Advantages:** Resilience (Ensures that a valid location is eventually returned.), User Experience (Reduces errors and improves the responsiveness of location-based features.)

- **Considerations:** Resource Usage (Requesting location updates can increase battery consumption. It’s important to balance update frequency with resource constraints), Error Handling (Robust error handling must be in place to manage cases where even the update fails.)

---

## Flutter

### a. Architecture pattern: MVVM Pattern (Model-View-ViewModel)

This diagram how data flows using the MVVM pattern. This diagram was adapted considering the book and the [Guides of Flutter Architecture](https://docs.flutter.dev/app-architecture/guide)

![MVVM](https://github.com/user-attachments/assets/5fe154a7-7195-4d5f-8d7b-4c0239c7e768)

#### Rationale

This pattern is convenient because it separates the UI logic from the business logic, making apps easier to scale, test, and maintain. The view (UI) is responsible for rendering widgets and handling user interactions, while the view-model manages the state and logic, transforming data from the model (repositories and services) into a format suitable for the UI. Repositories act as the source of truth, fetching and caching data, while services interact with external APIs or platforms. To implement this, we created Views (Flutter widgets), ViewModels (state management logic), and Models, ensuring that the ViewModels mediates between the View and the Model for clean, reusable code.

### b. Architecture design: Clean Architecture

All the following diagrams and informations are based on the following [Medium article](https://medium.com/@DrunknCode/clean-architecture-simplified-and-in-depth-guide-026333c54454)

The following is a high-level diagram of the Clean Architecture software design philosophy that emphasizes separation of concerns, making code easier to understand, maintain, and test. 

![image](https://github.com/user-attachments/assets/b66ff346-879e-498a-b6a9-abbd43b43d67)

The following is a diagram of the layers that compose this philosophy and that can be directly implemented with Flutter

![image](https://github.com/user-attachments/assets/adfc13b9-71f5-4a6f-9b1b-ec5296fc0c50)

#### Rationale

We selected to implement this philosophy because it is highly useful for our complex aplication. It promotes a clear separation of concerns, making software systems easier to understand, maintain, and scale. By isolating core business logic from external frameworks and UI, it ensures that changes in one layer (e.g., switching databases or updating the UI) do not ripple through the entire system. This independence enhances testability, flexibility, and long-term maintainability, making it ideal for complex applications that need to evolve over time.

To implement Clean Architecture, the system is divided into distinct layers, each with specific responsibilities. We implemented the following layers:  

- **Data Layer**: Handles data access and includes Data Sources (e.g., APIs, databases), Models (data structures), and Repositories (abstraction for data management).  
- **Domain Layer**: Contains the core business logic, including Entities (business objects), Use Cases (application-specific rules), and Repository Interfaces (decoupling from data sources).  
- **Presentation Layer**: Manages the user interface, comprising BLoCs (state and logic management), Pages (screens or views), Widgets (reusable UI components), and UI Controllers (for input handling).  

### c. Design Patterns

#### Facade

The following diagram show a high-level implementation of the Facade design pattern

![img](https://github.com/user-attachments/assets/d1c5ec89-9bdf-432b-8c9b-93ded2ff9383)

The rationale is found in a previous Flutter section

#### Repository

The following diagram show a high-level implementation of the Repository design pattern in Android. This image is from a [Medium Article](https://proandroiddev.com/the-real-repository-pattern-in-android-efba8662b754)

![image](https://github.com/user-attachments/assets/9d684e4f-a6f3-4064-961a-cac632a29946)

In particular, this pattern uses business logic components, repositories, data sources and data mappers, with a communication with domain models and DTOs. The full rationale is found in a previous Flutter section.

#### State

The following diagram show a high-level implementation of the State design pattern

![img](https://github.com/user-attachments/assets/54a2d80e-98d8-4dfd-a16d-3adb3c73e746)

The rationale is found in a previous Flutter section

# 4. List of implemented features (IF)

# 7. Video
[Link mp4]()
[Link canva](https://www.canva.com/design/DAGiYH4NiO4/50SMfDmwtYmG22K_QSd87A/edit?utm_content=DAGiYH4NiO4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 8. Contribution Report
> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- Implement and export material design components from material builder. Shared material design to Flutter and Kotlin according to defined aspects.

- Made corrections in the last app report according to feedback.

- Made the domain diagram with Sara Cárdenas.

- Made and refine the architectural styles, architectural patterns, tactics and rationales with other members.

- Made Kotlin architectural diagrams and rationales.

- Collected and corrected BQ for final implementation.

- Implement a BQ (reviews-screen-times)

- Implement a tactic (Fallback Mechanism for Location Acquisition)

- Implement 4 Kotlin Jetpack-compose-composables (RestaurantListRow, RestaurantCard, ProductListRow, ProductCard)

- Implement Kotlin HomeScreen and defined Kotlin Clean Arquitecture.

## Daniel Diaz's Contributions:

- Build code templates for the backend and Flutter repositories

- Implement entities, controllers and services in Nest.js backend with SQLite temporarily

- Refine and apply concepts to the prototype with Sara Cárdenas

- Approve first and suggest changes about the UI/UX propositions of MS6 and MS7

- Do the Architecture section of the app report

- Implement two Flutter views related with users (authentication screen, user screen)

- Implement two Flutter views related with food and restaurants (general restaurant tab, general food tab)

- Implement one Flutter views related with reservations (list of reservations screen)

- Connect the Flutter application with Firebase for Google Authentication

- Refine and apply concepts to the prototype with Sara Cárdenas

## Sara Cárdenas' Contributions:

- Define and refine important aspects of the UI/UX design (color palette, rationales, fonts, icons and images and navigational patterns)

- Refine and apply concepts to the prototype with Daniel Diaz 

- Do the UI/UX section of the app report

- Adapt and enhance the business questions from Sprint 1

- Make and refine the domain diagram with David Rojas

- Make and refine the context, components and deployment diagrams with Elkin Cuello

- Make and refine the architectural styles, architectural patterns, tactics and rationales with other members

- Make Flutter's architectural diagrams

- Collect functionalities - features for planning and this wiki

- Implement a business question

- Implement a design pattern (State)

- Implement four Flutter views - screens (product detail, book a table, food tab, reviews)

- Prepare the ethics video script and record my speech 

## Elkin Cuello's Contributions:

- Make the context, components and deployment diagrams with Sara Cárdenas

- Review and correct the app report

- Implement one bussiness question (What is the average load time of the restaurant details screen?)

- Implement the analytics pipeline

- Collected and corrected BQ for final implementation

- Made and refine the architectural styles, architectural patterns, tactics and rationales with other members.

- Implement Alerts screen and user profile screen

- Implement repository pattern

- Record ethics video

## Wilmer Arévalo's contributions:

- 

## Carlos Díaz's contributions:

- 