# 1. Business questions (BQs)

| #  | Question | Type | Justification |
|----|----------|------|--------------|
| 1  | How much time does it take on average for the app to display the recommended restaurants to users? | 1 | This question focuses on app performance and response time, which is essential for improving user experience but does not depend on user behavior. |
| 2  | What is the average load time of the restaurant details screen? | 1 | Measuring response time allows for backend optimizations, ensuring search filters function smoothly. |
| 3  | How frequently does the app experience crashes when users navigate through restaurant listings? | 1 | Identifies performance issues to improve system stability and user satisfaction. |
| 4  | What percentage of restaurant images fail to load properly within the app? | 1 | While primarily a performance issue, image loading also affects user experience and data-driven content display. |
| 5  | How much time on average do users stay in the recommendations section (main screen)? | 3 | Measures user engagement and interaction with the recommendation feature, allowing optimizations for better usability. |
| 6  | How often do users check restaurant reviews before making a dining decision? | 2 | Analyzes user behavior to determine the influence of reviews on restaurant selection. This question is also related with the recommendations or default sorts by relevance of the reviews. |
| 7  | What is the average daily reservation cancellation rate? | 3/4 | This metric is highly useful for understanding user behavior and identifying potential issues. A high cancellation rate could indicate problems with the booking process, service quality, pricing, or external factors. Tracking this allows for targeted improvements and resource allocation. Can also be helpful for creating new features such as cancelling a reservation in just one click|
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
| 22 | How far away are the restaurants of the user's area? | 2 | Helps improve user experience, because the app can prioritize the restaurants that are closer and that are highly recommendable to the user, so it helps the user deciding. It is also useful for having filter such as 'Near to you' |

## IDs Implemented BQs

**Kotlin:** 6, 2, 3

**Flutter:** 5, 1, 11

# 2. Analytics pipeline (AP)

![Analytics pipeline](https://github.com/user-attachments/assets/4f51d9e7-8411-42ed-b4a8-7f0d9c10d493)


## Analytics Pipeline Description for CampusBites

### **1. Data Source: CampusBites App**
- The primary source of user interaction data.
- Captures key user actions, app performance metrics, errors, and behavioral patterns through custom events.
- Utilizes Firebase SDKs to transmit data in real-time to the cloud.

---

### **2. Data Collection: Firebase**
- **Firebase Analytics**: Tracks standard events such as installations, sessions, and user interactions, along with custom-defined events.
- **Firebase Crashlytics**: Records detailed crash reports, including stack traces and contextual information.
- **Firebase Performance Monitoring**: Measures performance-related metrics like loading times and resource usage.
- Aggregates and prepares the collected data for export to downstream systems.

---

### **3. Data Storage: BigQuery**
- Automatically imports data exported from Firebase.
- Stores structured data in optimized tables for analytical querying.
- Enables execution of complex SQL queries for in-depth analysis.
- Transforms raw data into meaningful business models.
- Acts as a centralized repository for feeding visualization tools.

---

### **4. Data Visualization: Looker**
- Connects directly to BigQuery to access processed and transformed data.
- Empowers users to create interactive dashboards and custom visualizations.
- Facilitates the definition and tracking of KPIs and business metrics.
- Provides collaboration tools to share insights across teams.
- Supports the configuration of alerts based on critical metric thresholds.

---

### **Component Interactions**

#### **App → Firebase**
- The CampusBites app integrates Firebase SDKs to send event data in real-time.
- Events are automatically labeled and categorized.
- Firebase processes incoming events, enriching them with metadata and contextual information.

#### **Firebase → BigQuery**
- Firebase configures automated daily exports to BigQuery.
- Data is organized into specific tables based on type (e.g., analytics, crash reports, performance metrics).
- Ensures the integrity and traceability of the original data throughout the transfer process.

#### **BigQuery → Looker**
- Looker connects to BigQuery using native integration capabilities.
- Queries are executed directly within BigQuery, leveraging its robust processing power.
- Looker’s data modeling layer transforms raw tables into user-friendly structures tailored for business analysis.

---

## Rationale for CampusBites Analytics Pipeline Design

The CampusBites analytics pipeline leverages Firebase as the data collection layer due to its mobile-first approach, minimal implementation overhead, and unified platform for analytics, crash reporting, and performance monitoring. This feeds into BigQuery, selected for its seamless Firebase integration, scalability, and powerful SQL-based analysis capabilities that balance cost efficiency with processing power for growing datasets.

The pipeline culminates with Looker for visualization, chosen for its direct BigQuery connection that maintains data freshness, self-service analytics capabilities for non-technical stakeholders, and enterprise-grade security features. This three-tier architecture minimizes data latency through direct connections between components, reduces engineering burden by utilizing managed services, and provides a future-proof foundation that can scale independently as CampusBites grows while maintaining compliance and data lineage requirements.

# 3. General Architectural design (AD)

[Diagrams Link](https://lucid.app/lucidchart/1cc946af-2d64-4458-b1b8-871201cacfcc/edit?viewport_loc=-1167%2C-119%2C3924%2C1476%2Czv.2EQKVmOOp&invitationId=inv_c9478924-b6c5-4897-94db-dbe35fd522f9)

### Context diagram

[Link](https://github.com/user-attachments/assets/7635033f-81d4-46d6-a612-157513746d93)

![image](https://github.com/user-attachments/assets/7635033f-81d4-46d6-a612-157513746d93)

#### Rationale

This diagram is based on the Context canvas of the previous sprint. It represents the users, the clients (mobile and desktop apps), and the services (backend, analytics and persistence). We selected Nest.js for the previous experience of our members, its speed and ease of implementation, and its robustness. We also selected GCP services because of previous knowledge of all members, low costs, broad customization and the multiple integrated tools that Google Cloud provides. We also chose Firebase for its multiple services, in particular the analytic ones that integrate easily with the apps. Finally, we selected a NoSQL database to simplify operations, improve the connectivity with Firebase and reduce overhead.

### Class - domain diagram

[Link](https://github.com/user-attachments/assets/f6a6ac99-c028-40e3-afe2-c5f68172ce87)

![image](https://github.com/user-attachments/assets/f6a6ac99-c028-40e3-afe2-c5f68172ce87)

**Separation of the domain diagram** This is done to have an idea to form the components, used later.

There are two components, the User (blue) and the Restaurant (orange), for the UI and backend

[Link](https://github.com/user-attachments/assets/ffc50fa0-686d-4600-ad22-ac1de1fba4a3)

![image](https://github.com/user-attachments/assets/ffc50fa0-686d-4600-ad22-ac1de1fba4a3)

#### Rationale

We favored the construction of diagrams around real-world objects that are mapped in the application and their relationships as seen from the users' perspective. First, we used the context diagram and the last sprint artifacts to ideate. Later, from the proposed point of view, a user has a role, makes part of an institution, has food schedules, has some dietary preferences or needs, and has some badges too. A user interacts with a restaurant through visits, comments about a food item, published alerts of a restaurant and reservations.

On the other hand, a restaurant is recognized by some tags or value proposals; and has its own information, products, reviews, visits and alerts. Each product has some ingredients and/or discounts. Lastly, some the aforementioned real-life elements have an appearance and can be photographed, in order to differentiate and attract the public.

It should be noted that in that abstraction process, elements such as abstract classes, inheritance, compositions, various roles for associations, among others, were used. 

### Components diagram

[Link](https://github.com/user-attachments/assets/28153c67-5baf-4278-a00e-45f3e9881c99)

![image](https://github.com/user-attachments/assets/28153c67-5baf-4278-a00e-45f3e9881c99)

#### Rationale

We used the context and domain diagram to find segments that could be grouped together, to form cohesive and semantic components. We decided to go for two components, that represented the 'client' and the 'server' of the food business environment: Users and Restaurants. Later, we defined other ways to cluster components, by the way they operate or in which device they should be. By doing this, we can break down high level components as Firebase or Google Cloud in its services. Finally, we added components that specialize in additional services for the features (maps and authentication) or that provided an implementation of a pattern for both platforms (publisher-subscriber)

### Deployment diagram

[Link](https://github.com/user-attachments/assets/be6500cc-75a1-46be-bb9e-aa0551af16e3)

![image](https://github.com/user-attachments/assets/be6500cc-75a1-46be-bb9e-aa0551af16e3)

Finally, we used the components diagram as a base to arrange them in different 'client' and 'server' devices or machines. Some of them are on the cloud for scalability and ease of implementation. They interact by using multiple protocols in different layers, but we showed only the main protocol, that was a REST API in most of the cases. We decided to show two mobile clients in this diagram, one using the Flutter app and other using the Kotlin one. This was done for generalization purposes, and by the fact that a real user only should only have one version of the app.

### Rationale behind the software tools

The following tools were chosen based on their functionalities, adaptability, and ease of integration without leading to overly burdensome implementations for the purposes of the course and the app.

The choice of Firebase Firestore is based on the need for a highly scalable and managed NoSQL database service, which also integrates natively with other services such as Firebase Analytics, Crashlytics, and Performance. By taking advantage of this integration, benefits are obtained in the automatic collection of usage metrics, error tracking, and performance measurements, without the need to maintain additional infrastructure. The use of NestJS for the backend responds to its modular architecture and its native support for TypeScript, which facilitates the organization and maintenance of the code, as well as communication with the Firebase database for CRUD operations. This combination of services allows the Android application to communicate with a reliable platform that simplifies administration and ensures efficiency in both reading/writing and capturing telemetry data.

On the other hand, BigQuery is chosen to centralize and process large volumes of data from Firebase's analytical services, allowing for advanced queries and deep analysis of the information collected. This analytical layer is further enhanced by the Analytical Backend (or analysis logic), which integrates with BigQuery to generate aggregates and prepare data for the Analytical Dashboard. In this way, business teams or application managers can access processed and visualized information in near real time, enabling more agile, data-driven decision making. The architecture as a whole allows for seamless scaling as the user base grows and analysis requirements become more complex. Lastly, Looker was the preferred option for the dashboard, given the ease of integration with Google Cloud services and its compelling graphics, which are very suitable for our business questions.


## 3.2. Architectural styles

The following items were classified as styles in accordance with the [course book](https://se4ma.gitbook.io/book/chapter7/architects-golden-gun-styles-and-patterns) and its linked video [Types of Architectural Styles - Georgia Tech - Software Development Process](https://www.youtube.com/watch?v=JLbo9Lvvy5M)

However, it was also found in different credible sources that pub-sub is also considered ab architectural pattern, so this model was added in two sections. [Geeks for geeks](https://www.geeksforgeeks.org/what-is-pub-sub/) [Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber) [Dev.to](https://dev.to/nilebits/design-pattern-publisher-subscriber-5136) [Baeldung](https://www.baeldung.com/cs/publisher-subscriber-model)

### 3.2.1. Architectural styles

#### Pipes-and-filter 

It is from the data-flow family. This style is ideal for the analytics pipeline, so it is going to be used for the data extraction, transformation and presentation on dashboards. This is done with the objective of answering the business questions for the analytics persona in a graphic way.

#### Client - server

It is from the call-return family. This style is ideal for the backend engine, because it is going to manage the mobile and desktop clients' requests by exposing services and resources.

#### REST (Representational State Transfer)

It is from the event-based and call-return families. This style is ideal for the backend engine, because it is going to fulfil the mobile and desktop clients' requests. This will be done by exposing endpoints that make us of HTTP verbs.

#### Publish-Subscribe

It is from the event-based family. This style is suitable for dealing with real-time updates and notifications in CampusBites. Publishers (restaurants) generate events like schedule changes or new products, and Subscribers (users) react to events by displaying notifications or changing the UI. 

### 3.2.2. Architectural patterns

#### MVVM (Model-View-ViewModel)

It corresponds with the multi-tier style and call-return family. The MVVM pattern is ideal for CampusBites app since it separates concerns into Model (business rules and data), View (UI), and ViewModel (middleman between Model and View). With this structure, there is support for a reactive UI, real-time updates, and easier testing. MVVM is especially suitable in Android app development since it is the one advised by Google, supported by APIs like LiveData and ViewModel.

#### Publish-Subscribe pattern implemented with a message queue

It is an asynchronous messaging pattern. This pattern is suitable for dealing with real-time updates and notifications in the app. Publishers (restaurants) generate events like schedule changes or new products and wrap them as messages, and Subscribers (users) react to events by displaying notifications. The pattern decouples the components, makes it more efficient, and is suitable for asynchronous communication, so it scales well with heavy event loads. 


## 3.3. Design patterns for each platform

We used as reference [Refactoring Guru - Design patterns](https://refactoring.guru/design-patterns)

For the repository pattern, we used [Geeks for geeks](https://www.geeksforgeeks.org/repository-design-pattern/) and a [DhiWise article](https://www.dhiwise.com/post/the-complete-guide-to-the-repository-pattern-in-flutter)

### Flutter

- **Facade:** It is is a structural pattern that provides a simplified interface to a library, a framework or any other complex set of classes. In CampusBites, the Facade pattern is useful to simplify working with third-party APIs like Google Maps. Instead of dealing with the intricacies of the APIs themselves, we use a Facade to provide a simple and uniform interface. For example, when retrieving nearby restaurants or displaying their locations, the Facade takes care of all the heavy lifting so that the code is more manageable and less prone to bugs. If the API should ever change, we simply need to update the Facade with little disruption to the rest of the application.

- **Repository:** It is a structural pattern that abstracts data access, providing a centralized way to manage data operations. By separating the data layer from business logic, it favors code maintainability, testability, flexibility and separation of concerns. This facilitates working with various data sources in the application. This pattern requires three components: the model, a repository class that serves as an intermediary, and the data provider. It is worth noting that this pattern should be used exclusively for operations related to persistence. 

- **State:** It is a behavioral pattern that lets an object alter its behavior when its internal state changes, so it appears as if the object changed its class. The State pattern is essential in handling the lifecycles of reservations in CampusBites. Reservations can be in states like pending, confirmed, or canceled, and the State pattern packages up the behavior for each state. This allows easy management of transitions, such as when a user confirms or cancels the reservation, and enables the app to react appropriately. For example, confirmation of a reservation can trigger notifications and live updates to restaurant availability. This ensures the code is scalable and neat as we add more features.

### Kotlin

- **Facade:** It is a structural pattern that provides a simplified interface to a complex system of subsystems. In *CampusBites*, the Facade pattern centralizes access to core functionalities such as order management, payments, and restaurant recommendations. Instead of interacting directly with multiple internal services, clients use a facade that hides the underlying complexity and coordinates the necessary calls. This improves modularity and facilitates system evolution without affecting service consumers.  

- **Repository:** It is a pattern that abstracts the data access layer, providing a consistent interface for retrieving and storing information. *CampusBites* uses the Repository pattern to manage restaurant, menu, and order data, ensuring that database access logic is separate from the rest of the application. By encapsulating queries and persistence operations in dedicated repositories, code reuse, component testing, and storage implementation independence are improved.  

- **State:** It is a behavioral pattern that allows an object to change its behavior when its internal state changes. In *CampusBites*, the State pattern is used to manage the order lifecycle. Each order can have different states, such as "Pending," "In Preparation," "On the Way," or "Delivered." Instead of using multiple scattered conditionals, each state is encapsulated in a specific class, allowing orders to transition dynamically and in an organized manner. This improves maintainability and reduces code complexity.  


## 3.4. Tactics

- **Caching:** It is the process of storing copies of files in a cache, or temporary storage location, so that they can be accessed more quickly. The rationale behind this is that caching is a powerful technique for solving some scalability and performance issues. 

- **Remove unused resources:** This data and resourses removal tactic is vital for achieving adequate performance. The rationale behind this tactic is that this good practice is is one of the must-do micro-optimizations for mobile apps.

- **Component-based architecture**: The selected development platforms encourage breaking the UI into reusable, self-contained components (called widgets in the case of Flutter), and we followed this good practice. These building blocks can be composed to create more complex UIs. This tactic promotes modularity and separation of concerns. For these reasons, it benefits maintainability, reusability and composability quality attributes.

- **Color Contrast and Visual Design:** We designed the mockups thinking about ensuring sufficient color contrast between text and background to make content readable for users with low vision. In addition, we avoided relying solely on color to convey information, so we used text labels and icons in addition to color. These tactics are useful for improving accessibility


# 4. Architectural design (AD) for each platform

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

# 5. List of implemented features (IF)

[Link prototype](https://www.figma.com/design/CCEovG9sfTX0uWewEOfsPA/ISIS3510-Gastronomic-Offer?node-id=219-1050&t=m9LG1zVqNEN2Gm93-1)

**List of Special features**

a. Sensor

b. Answers type 2 questions

c. Context aware

d. Smart features

e. Authentication

f. External services (One functionality different form authentication should be connected to the backend)

**Features**

| ID  | Feature                                             | Special feature                                      |
|-----|-----------------------------------------------------|------------------------------------------------------|
| 01  | Log in with Google                                  | Authentication                                       |
| 02  | View User Profile                                   |                                                      |
| 03  | Edit User Profile                                   |                                                      |
| 04  | View saved restaurants                              |                                                      |
| 05  | View the detail of a food product                  | Smart feature - Dynamic Dietary Alerts - Optional    |
| 06  | View home page (search bar, food categories, restaurant recommendations) | Smart feature - Personalized recommendations |
| 07  | Seach food items                                    |                                                      |
| 08  | Search restaurants                                  |                                                      |
| 09  | Apply filters (food and preferences)                |                                                      |
| 10  | View the food items of a category                  |                                                      |
| 11  | View the restaurants of a category                 |                                                      |
| 12  | View the general information of a restaurant       | Smart feature - Predictive Wait Times - Optional     |
| 13  | View the food items of a restaurant                |                                                      |
| 14  | Book a restaurant's table or spot                  |                                                      |
| 15  | View the restaurant's location with Google Maps and route indications | External services - Google Maps                    |
| 16  | View the reviews of a restaurant                   |                                                      |
| 17  | Write / Reply to a review                          |                                                      |
| 18  | View the alerts of saved restaurants               |                                                      |
| 19  | View and vote an alter of a saved restaurant       |                                                      |
| 20  | Report a review                                     |                                                      |
| 21  | Receive notifications                              | Answers type 2 questions<br>Context aware - Contextual Notifications |
| 22  | Adapt navigation feature                           | Sensors<br>Context aware - Adaptive Navigation - Optional |
| 23  | Adapt screen brightess                             | Sensors<br>Context aware - Adaptive Screen Brightness - Optional |

# 6. Ethics Video

[Link video](https://github.com/ISIS3510-Moviles/.github/blob/main/S2/Ethical%20reflection%20-%20Sprint%202.mp4)
[Link canva](https://www.canva.com/design/DAGiYH4NiO4/50SMfDmwtYmG22K_QSd87A/edit?utm_content=DAGiYH4NiO4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 7. Contribution Report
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

- Implement the Facade pattern to simplify the Authentication logic

- Record ethics video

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

- Build code templates for the Flutter Screens

- Create the Flutter project and implement the global configuration such as Color Palette, Typography, and Clean Architecture Structure

- Create the initial screen of the Flutter App, implementing the Routing Configuration and initial structure

- Connect the Google Maps API, and set it up available for Android, iOS, and Web devices

- Approve first and suggest changes about the UI/UX propositions of MS6 and MS7

- Do the Dependencies section of the app report

- Implement the template for Tab views in Flutter in the detail of a restaurant

- Implement the Flutter's AppBar and the correct Scroll behavior

- Implement one Flutter view related with restaurants (Home Screen)

- Implement two Flutter views related with restaurant attributes (description restaurant tab, arrive restaurant tab)

- Implement one Flutter views related with filters (Drawer of filters for restaurants in the Home Screen)

- Connect the Flutter application with Firebase for Google Authentication

- Refine and apply concepts to the prototype with Daniel Diaz

- Implement the Repository pattern to decoupling responsibilities between logic layer and datasource layer

- Record ethics video

## Carlos Díaz's contributions:

- Implement Facade Pattern

- Record my speech for the ethics video

- Implement BQ question functionality (Related to crashes)

- Implement user synchronization with the app

- Implement map feature in the app

- Implement context aware feature (get distance between the user and a restaurant)

- Implement Restaurant Detail Screen

- Implement Search Screen for products and restaurants

- Switch the backend to Firebase and implement authentication

- Import some logos for the app

- Deploy the backend in gcp

- Make the backend service, certified in a public domain (https://mobiledev.chickenkiller.com)

