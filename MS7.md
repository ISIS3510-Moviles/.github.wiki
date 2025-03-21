# 1. Complementing Value Proposition (Smart Features/CAS features)

### Value proposition

CampusBites transforms the way students and staff navigate campus dining by centralizing food discovery into a single, user-driven platform. By leveraging real-time updates, crowdsourced reviews, and text-based location descriptions, the app eliminates the frustration of outdated or incomplete information, making it easier to find meals that match dietary needs, budgets, and schedules. Unlike conventional food discovery platforms, CampusBites prioritizes hidden vendors and equitable visibility, ensuring that small businesses receive the same exposure as well-known eateries. With features like allergen filters, wait-time estimates, and offline accessibility, the platform enhances efficiency, inclusivity, and transparency, ultimately creating a seamless and informed dining experience for the entire university community.

### Smart Features

| Feature                     | Description                                                                                                                               | Value Generated                                                                                    |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Personalized Recommendations | Uses machine learning to analyze user preferences and past behavior to suggest tailored options. Example: "Based on your history, try the new vegan taco stand near the library!" | Reduces decision fatigue, increases discovery of relevant vendors, and boosts user retention.   |
| Predictive Wait Times        | Leverages historical foot traffic data and real-time check-ins to estimate wait times. Example: "Café Green: 8-min wait (usually 15 mins at this time)." | Saves time, improves schedule adherence for busy users, and balances vendor traffic.           |
| Dynamic Dietary Alerts       | Automatically flags allergen risks in user-uploaded menus using NLP. Example: "Warning: This dish contains nuts (mentioned in 3 reviews)." | Enhances safety for users with dietary restrictions and builds trust in crowdsourced data.     |

### Context-Aware System Features

| Feature               | Description                                                                                                           | Value Generated                                                          |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Adaptive Navigation   | Uses GPS, ambient light sensors, and Wi-Fi signals to switch between GPS maps (outdoor) and text directions (indoor/low signal). After being outdoors with GPS and adapting automatically to text directions, there is still an option to "Go back to GPS guidance?" for error handling | Ensures reliability in diverse environments, reducing frustration and misdirection. |
| Adaptive Screen Brightness  | Uses ambient light sensors to increase or decrease screen brightness almost automatically. After being indoors and adapting to more brightness outdoors, there is still an option to "Undo increase in screen brightness?" for error handling and personal preferences. There is also a way to disable this feature in order to avoid confronting with user preferences or habits | Ensures easy visualization of the app outdoors, reduces eye fatigue. |
| Contextual Notifications | Triggers alerts based on time, location, and user habits. Example: "The smoothie cart you love is 100m away and closes in 20 mins!" | Drives spontaneous visits, supports vendors, and reduces FOMO (fear of missing out). |

### CAS Components

#### Sensors
- GPS  
- Camera  
- Ambient light sensor  
- Accelerometer  

#### Processing Layer

| Tool                                      | Purpose                                                                 |
|-------------------------------------------|-------------------------------------------------------------------------|
| ML Model (TensorFlow Lite)                | Predicts meal preferences and vendor popularity trends.                 |
| NLP Engine (Google Cloud Natural Language) | Extracts allergens/keywords from user reviews and menus.                 |
| Raw data processing | Allows temporal changes in the GUI based on the sensors' signals |

#### Actuators
- Push notifications
- In-app alerts
- Dynamic UI adjustments (Floating dialogs or buttons, overall visualization)

### Differentiation From Competitors

Broadly speaking, the app differentiates with hybrid navigation, equity focused tagging and focus on the university niche.

| Competitor   | Limitation |
|-------------|------------|
| Google Maps | No campus-specific context adaptation (e.g., indoor text guidance). It also lacks campus specific filters and locations |
| Yelp        | It has static data. It has no information nor directions for hidden sports or gems. It also lacks real-time, sensor-driven updates. |
| Instagram   | It relies on hashtags because it does not have structured data from the user nor restaurants. It is focused on passive discovery, not on proactive exploration. It lacks context-aware recommendations concentrated in the problem too. |

# 2. Applying UI/UX Concepts to Prototype

## 2.1. Color palette and its rationale

### Main palette

The main palette is composed of five colors (Primary, secondary, accent, background and text)

**Approximate name of the colors:** Orange Pantone (#f46417), Orange web (#f9a825), Dark spring green (#277a46), White smoke (#f5f5f5), Oxford blue (#11203a)

![image](https://github.com/user-attachments/assets/de1caafb-f8b1-4a87-9d4a-4272cdf77c61)

### Status colors

Success, error and warning colors were incorporated based on the main colors

**Approximate name of the colors:** Dark spring green (#277a46), Crimson (#dc143c), Orange web (#f9a825),

![image](https://github.com/user-attachments/assets/b9d81655-2ea0-4f0a-9151-3950580d814c)

### Rationale

**Orange Pantone:** For the primary color. It is a strong orange. This vibrant hue evokes energy, enthusiasm and warmth, making it ideal for capturing attention and creating a sense of excitement around food discovery. It also aligns with the app’s mission to foster community engagement and inclusivity, as orange is often associated with friendliness and approachability.

**Orange web:** For the secondary color. It is an amber yellow or a light orange. This softer, warmer shade complements the primary orange while maintaining a cohesive color palette. It adds a touch of playfulness and creativity, reflecting the app’s user-driven, dynamic nature. Its lighter tone also ensures visual hierarchy, allowing the primary color to stand out while still being harmonious.

It was also selected for the warning color, because this status its typically related with yellow.

**Dark spring green:** For the accent color. It is a vivid dark green. This color introduces a refreshing and natural contrast to the warm oranges, symbolizing sustainability, healthy food choices, money and growth. It aligns with the app’s emphasis on dietary preferences, ingredient transparency and vendors support. The green also adds a calming balance to the energetic orange palette, creating a visually appealing and well-rounded design.

It was also selected for the success color, because this status its typically related with green.

**Crimson:** For the error color. It is a slightly dark red. This color was selected because this status its typically related with red.

**White smoke:** For the background. It is a light gray similar enough to white. This neutral tone provides a clean and modern foundation, ensuring that the vibrant primary and secondary colors pop without overwhelming the user. It enhances readability and creates a sense of spaciousness, making the interface feel intuitive and user-friendly.

**Oxford blue:** For the main texts and paragraphs. It is an elegant dark blue similar enough to black. This sophisticated color offers high contrast against the light background, ensuring readability and accessibility. Its deep professional tone conveys trust and reliability, reinforcing the app’s commitment to accuracy and transparency in information. The blue also adds a subtle contrast to the warm palette, creating a balanced and polished aesthetic.

### Contrast checks

The standard was more or equal to 4.5:1 for accessibility.

**Appropriate for text and background**

White smoke - Oxford blue: 14.91:1

Orange web - Oxford blue: 8.25:1

Orange Pantone - Oxford blue: 5.17:1

Dark spring green - White smoke: 4.87:1

Crimson - White smoke: 4.58:1

**Not appropriate for text and background**

Crimson - Oxford blue: 3.26:1

Dark spring green - Oxford blue: 3.06:1

Orange Pantone - White smoke: 2.88:1

Orange web - Dark spring green: 2.69:1

Crimson - Orange web: 2.53:1

Orange web - White smoke: 1.81:1

Orange Pantone - Dark spring green: 1.69:1

Orange Pantone - Orange web: 1.59:1

Orange Pantone - Crimson: 1.59:1

Crimson - Dark spring green: 1.06:1

## 2.2. Fonts

The selected font was [DM Sans](https://fonts.google.com/specimen/DM+Sans/about). It is a low-contrast geometric sans serif design, intended for use at smaller text sizes. DM Sans supports a Latin Extended glyph set, enabling typesetting for English and other Western European languages.

For titles, subtitles and bold text, we will use the Bold (600) weight. For paragraphs, we will use Regular (400).

**Example:**

![image](https://github.com/user-attachments/assets/e8094363-9301-4e9e-82aa-4f9e23191043)

## 2.3. Icons

### Proposed logotype

It displays the name of the app, a slogan, as well as a 'fast Mexican taco'. The logo represents food, the variety of the campus gastronomical offer and the dynamism that we want to offer to our users.

![image](https://github.com/user-attachments/assets/0ab65934-0030-4314-95cc-1e835dec8e04)

### Icons

They are from Material Design 3. They were selected for their relationship with Android, their consistency and belonging to a well-known standard. It should be noted that the icons are going to be used in both platforms (Flutter and Kotlin for Android). 

The selected icons are not full, they have an empty fill. There are some examples from the prototype.

![image](https://github.com/user-attachments/assets/024ffbc0-3ec3-4e7a-a87c-2bd269d98e76)

## 2.4. Images and illustrations

The **images** are realistic, because we are going to show real dishes offered by the restaurants. However, we are also going to display the restaurants logotypes, and they are usually animated in 2D with fewer colors.

![image](https://github.com/user-attachments/assets/22539a74-2309-4217-a3dd-85330ca6bb1d)

![image](https://github.com/user-attachments/assets/8f5113ca-13b7-4fe2-90fd-ed7bf20b5d4c)

## 2.5. UI prototype

[Link prototype](https://www.figma.com/design/CCEovG9sfTX0uWewEOfsPA/ISIS3510-Gastronomic-Offer?node-id=219-1050&t=m9LG1zVqNEN2Gm93-1)

## 2.6. Navigational patterns

The notifications, home link and pull to refresh navigational patterns are used. As for the content patterns, there is a consistent use of tags, cards, categorization, carousels and continuous scrolling as patterns. Finally, there is a top navbar, as well as an explicit, labeled back button for accessibility. 

# 3. Other deliverables

## 3.1. Architectural design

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

- **Strategy:** It is a behavioral pattern that defines a family of algorithms, puts each of them into a separate class and makes their objects interchangeable. In CampusBites, the Strategy pattern is used to dynamically choose the best restaurant recommendation algorithm. Different strategies, such as sorting by distance, cuisine type, or user ratings, are encapsulated in separate classes. This allows the application to switch between recommendation algorithms effortlessly based on user preferences. If the recommendation logic ever needs to change, you only have to update or add the relevant strategy, ensuring minimal disruption to the rest of the system.

- **Decorator:** It is a structural pattern that attaches new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors. The Decorator pattern in CampusBites enhances menu items by adding extra features like promotions, discounts, or seasonal specialties. Instead of modifying the core menu item class, decorators wrap around these objects, enriching them with additional behaviors or attributes. This modular approach keeps the base code intact while allowing for flexible enhancements, making it easier to introduce new features without a major refactor.

- **Command:** It is a behavioral pattern that turns a request into a stand-alone object that contains all information about the request. CampusBites leverages the Command pattern to encapsulate user actions such as placing an order, canceling a reservation, or modifying a booking. Each action is represented as a command object that contains all the necessary data to perform the operation. This design simplifies the management of user interactions by enabling features like action history, undo/redo functionality, and centralized command processing, ultimately resulting in a more modular and maintainable codebase.

## 3.4. Tactics

- **Caching:** It is the process of storing copies of files in a cache, or temporary storage location, so that they can be accessed more quickly. The rationale behind this is that caching is a powerful technique for solving some scalability and performance issues. 

- **Remove unused resources:** This data and resourses removal tactic is vital for achieving adequate performance. The rationale behind this tactic is that this good practice is is one of the must-do micro-optimizations for mobile apps.

- **Component-based architecture**: The selected development platforms encourage breaking the UI into reusable, self-contained components (called widgets in the case of Flutter), and we followed this good practice. These building blocks can be composed to create more complex UIs. This tactic promotes modularity and separation of concerns. For these reasons, it benefits maintainability, reusability and composability quality attributes.

- **Color Contrast and Visual Design:** We designed the mockups thinking about ensuring sufficient color contrast between text and background to make content readable for users with low vision. In addition, we avoided relying solely on color to convey information, so we used text labels and icons in addition to color. These tactics are useful for improving accessibility
