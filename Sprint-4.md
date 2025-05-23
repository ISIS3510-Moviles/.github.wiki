# Sprint 4

# 1. Value proposition

## 1.1. General value proposition

### 1.1.1. Problem description

Uniandes campus often suffer from fragmented and inconsistent food information, making it difficult for students and staff to discover dining options efficiently. Many eateries lack online visibility, relying on word-of-mouth or outdated listings, leading to missed opportunities for both vendors and consumers. Limited ingredient transparency poses risks for individuals with dietary restrictions, while high foot traffic at popular spots results in long wait times. Additionally, small or lesser-known vendors struggle to attract customers due to prime-location bias and costly advertising. Without a centralized, community-driven solution, campus dining remains inefficient, inequitable, and difficult to navigate.

### 1.1.2. Solution description

The Campus Bites App addresses the fragmentation of gastronomic offerings around the university by creating a centralized, community-driven platform. The app uses text-based location descriptions (e.g., “Next to the red mural behind the engineering building” or “Second floor of the student union, left of the vending machines”) to guide users to food spots efficiently. Users can search for eateries by meal type (breakfast, lunch, snacks), dietary preferences (vegan, gluten-free), price range, and proximity. Each vendor profile includes crowdsourced reviews, photos, ingredient lists, and real-time updates (e.g., “Closed for renovations until Friday” or “New smoothie bowl added!”). Students and staff can subscribe to their favorite spots to receive alerts about special offers, hours, or menu changes, and reservations can be made directly through the app to avoid wait times. By aggregating scattered information into one intuitive interface, the app eliminates the need for word-of-mouth discovery and empowers users to explore diverse options confidently.

The app fosters a sustainable ecosystem by prioritizing community collaboration. Vendors, students, and staff contribute to the platform by updating details, leaving reviews, and sharing directions, ensuring accuracy and freshness. Small or hidden vendors gain visibility through tags like “Student Favorite” or “Budget-Friendly,” reducing reliance on expensive advertising. For users with dietary restrictions, ingredient transparency and filters minimize the risk of allergen exposure, while time-strapped individuals benefit from quick searches (e.g., “Coffee under $2 near me”). By decentralizing discovery from prime-location bias, the app promotes equitable growth for all establishments and transforms the campus food culture into a more inclusive, dynamic, and transparent experience. This approach not only solves the immediate problem of fragmented information but also strengthens the local economy and community ties.

### 1.1.3. Value proposal

CampusBites transforms the way students and staff navigate campus dining by centralizing food discovery into a single, user-driven platform. By leveraging real-time updates, crowdsourced reviews, and text-based location descriptions, the app eliminates the frustration of outdated or incomplete information, making it easier to find meals that match dietary needs, budgets, and schedules. Unlike conventional food discovery platforms, CampusBites prioritizes hidden vendors and equitable visibility, ensuring that small businesses receive the same exposure as well-known eateries. With features like allergen filters, wait-time estimates, and offline accessibility, the platform enhances efficiency, inclusivity, and transparency, ultimately creating a seamless and informed dining experience for the entire university community.

## 1.2. Implemented features

_This is a paragraph_

## 1.3. Implemented BQs

_This is a paragraph_

## 1.4. Proposed Revenue Model

CampusBites operates on a freemium model, ensuring accessibility for all students and staff while offering value-added services for vendors. Small vendors can create free listings, benefiting from increased visibility, while premium features such as enhanced placement in search results, promotional banners, and targeted discount campaigns are available through a subscription model. Additionally, the platform generates revenue through in-app advertising, allowing businesses to reach a highly engaged audience with relevant promotions and offers. A commission-based model is applied to in-app reservations and exclusive vendor deals, ensuring sustainable monetization without compromising the platform’s community-driven ethos.

## 1.5. Collected data

_This is a paragraph_

# 2. Micro-optimizations

## 2.1. Flutter

### MO-F-1: Name

**Design:**



**Code before implementation:**



**Results of profiling tool before implementation:**



**Code after implementation:**



**Results of profiling tool after implementation:**



## 2.2. Kotlin

### MO-K-1: Name

**Design:**



**Code before implementation:**



**Results of profiling tool before implementation:**



**Code after implementation:**



**Results of profiling tool after implementation:**




# 3. List of features:

## 3.1. List of special features

a. Sensors

b. Answers type 2 questions

c. Context aware

d. Smart features

e. Authentication

f. External services

## 3.2. Features

| ID | Feature | Special feature | Sprint |
|---|---|---|---|
| 01 | Log in with Google as user | Authentication | Sprint 2 |
| 02 | Log out | Authentication | Sprint 3 |
| 03 | View user profile |  | Sprint 2 |
| 04 | Edit user profile |  | Sprint 2 |
| 05 | View saved products |  | Sprint 3 |
| 06 | View home page (list of restaurants) |  | Sprint 2 |
| 07 | View restaurant recommendations | Smart feature - Personalized recommendations | Sprint 2 |
| 08 | Search restaurants |  | Sprint 3 |
| 09 | View the list of food tags |  | Sprint 2 |
| 10 | View the detail of a food tag (restaurants and products) |  | Sprint 2 |
| 11 | Apply filters (food and dietary tags) |  | Sprint 2 |
| 12 | View the general information of a restaurant | Sensors - GPS<br>Answers type 2 questions - BQ 22<br>Context aware - Distance | Sprint 2 |
| 13 | View the list of food products of a restaurant |  | Sprint 2 |
| 14 | View the detail of a food product |  | Sprint 2 |
| 15 | Save a product |  | Sprint 3 |
| 16 | Make a reservation |  | Sprint 2 |
| 17 | View the restaurant's location with Google Maps and route indications | Sensors - GPS<br>External services - Google Maps<br>Context aware - Live location | Sprint 2 |
| 18 | View the reviews of a restaurant |  | Sprint 2 |
| 19 | Write a review |  | Sprint 2 |
| 20 | View the user's reservations |  | Sprint 3 |
| 21 | Receive reservation notifications | Answers type 2 questions - BQ 7<br>Context aware - Contextual Notifications | Sprint 3 |
| 22 | View the alerts of saved restaurants |  | Sprint 2 |
| 23 | View and vote an alert of a saved restaurant |  | Sprint 2 |
| 24 | Log in with Google as a restaurant | Authentication | **Sprint 4** |
| 25 | Create a restaurant's information |  | **Sprint 4** |
| 26 | Update a restaurant's information |  | **Sprint 4** |
| 27 | View the reservations of a restaurant |  | **Sprint 4** |
| 28 | Cancel a reservation of a restaurant |  | **Sprint 4** |
| 29 | Add a product of a restaurant |  | **Sprint 4** |

# 4. BQs

| #  | Question | Type | Justification | When it was implemented? | Who implemented it? |
|----|----------|------|--------------|---------------------------|---------------------|
| 1  | How much time does it take on average for the app to display the recommended restaurants to users? | 1 | This question focuses on app performance and response time, which is essential for improving user experience but does not depend on user behavior. | Sprint 2 | Daniel Diaz |
| 2  | Which are users' favorite ingredients? | 2 | Knowing which ingredients users prefer allows you to prioritize filtering in the application using these ingredients, improving the user experience. | Sprint 2 | Elkin Cuello |
| 3  | How frequently does the app experience crashes when users navigate through restaurant listings? | 1 | Identifies performance issues to improve system stability and user satisfaction. | Sprint 2 | Carlos Díaz |
| 4  | What percentage of restaurant images fail to load properly within the app? | 1 | While primarily a performance issue, image loading also affects user experience and data-driven content display. | Sprint 3 | Sara Cárdenas |
| 5  | How much time on average do users stay in the recommendations section (main screen)? | 3 | Measures user engagement and interaction with the recommendation feature, allowing optimizations for better usability. | Sprint 2 | Sara Cárdenas |
| 6  | How often do users check restaurant reviews before making a dining decision? | 2 | Analyzes user behavior to determine the influence of reviews on restaurant selection. This question is also related with the recommendations or default sorts by relevance of the reviews. | Sprint 2 | David Rojas |
| 7  | How much time is left until the user's next reservation is ready? | 2 | Measures the time remaining for the next reservation done by a user. It is useful for guiding and reminding the user of their reservation before the selected time. This can be done via a notification and later indicating the route. | Sprint 2 and 3 | Wilmer Arévalo y Carlos Díaz |
| 8  | What is the abandonment rate of a restaurant's details screen after applying search filters? | 2/3 | Evaluates user behavior and identifies potential usability issues, such as ineffective filtering or poor restaurant descriptions. |  |  |
| 9 | Which core functionalities are being used on average less than five times per week across the entire user base? | 3 | Identifies underutilized features that may need improvement, removal, or replacement. | **Sprint 4** | **Sara Cárdenas** |
| 10  | What percentage of users apply filters when searching for restaurants? | 3 | Helps refine search functionalities and improve discoverability based on user preferences. | Sprint 3 |  Daniel Diaz |
| 11  | How often each dietary filter (e.g., vegan, gluten-free, nut-free) is used? | 3/2 | It helps adding, removing and updating the dietary filters offered in the app functionality. It also helps to adapt these filters to improve user experience and the fulfilment of their needs | Sprint 2 | Wilmer Arévalo |
| 12 | How often do users utilize the reservation feature? | 3 | It helps to take action by updating or removing the functionality according to the user preferences materialized in the overall user interaction | Sprint 3 | David Rojas |
| 13 | How often do users press on personalized restaurant recommendations compared to general search components? | 3/2 | Evaluates the effectiveness and preference of personalized content features in enhancing user experience. It is closely related with the recommendation features. |  |  |
| 14 | Which are the most visited restaurants? | 4 | Provides business insights for vendors, helping campus planners and restaurant owners make informed decisions. | Sprint 3 | Wilmer Arévalo |
| 15 | How does restaurant popularity fluctuate throughout the week? | 4 | Helps businesses and campus planners adapt to the users behaviors and preferences throughout the week, and evaluate the influence of promotions on specific days. | **Sprint 4** | **David Rojas** |
| 16 | Which are the peak dining hours? | 4 | Helps businesses and campus planners optimize staffing, opening hours and promotions based on traffic patterns. | **Sprint 4** | **Wilmer Arévalo** |
| 17 | What percentage of users rely on real-time community updates before making a dining decision? | 4 | Measures user behavior while also providing business insights about how important real-time updates are in driving restaurant visits. | Sprint 3 | Elkin Cuello |
| 18 | How does the frequency of user-generated reviews correlate with restaurant popularity trends? | 4/2 | Combines user interaction data and business insights to determine if an increase in reviews translates into higher traffic for certain restaurants. It is helpful to recommend popular restaurants to the users based on this metric. |  |  |
| 19 | What types of cuisine receive the highest ratings from users? | 4/2 | Identifies demand trends to improve food variety and vendor offerings. The ratings are correlated with user satisfaction, and these cuisines can be recommended in a higher degree to improve user experience. |  |  |
| 20 | Which in-app restaurant discovery method (e.g., search, recommendations, proximity) leads to the most reservations? | 2/3/4 | Assess user behavior with different discovery tools, as well as overall business impact on restaurant reservations. It is also useful to identify the relevance of the offered discovery functionalities in order to make changes that improve user experience. |  |  |
| 21 | How do restaurant ratings correlate with waiting times during peak hours? | 2/3/4 | Helps improve user experience, assess the usefulness of waiting time functionalities according to the users, and provides data-driven insights for restaurant operations. |  |  |
| 22 | How far away are the restaurants of the user's area? | 2 | Helps improve user experience, because the app can prioritize the restaurants that are closer and that are highly recommendable to the user, so it helps the user deciding. It is also useful for having filter such as 'Near to you' | Sprint 2 | Carlos Díaz and Sara Cárdenas |
| 23  | What is the number of cancelled reservations per day of the week? | 3/4 | This metric provides clearer insights into user behavior patterns across the week. It helps identify specific days with higher cancellation rates, which can inform staffing, pricing strategies, or UX improvements. It can also guide the development of features like more flexible cancellation policies on certain days. | Sprint 3 | Carlos Díaz | 
| 24  | Who are the top 5 vendors adding the most products to their restaurant profiles each month? | 4 | This question collects data to identify the most active vendors in terms of product uploads. It helps detect highly engaged partners, inform reward programs, and prioritize support or promotions for top contributors. | **Sprint 4** | **Carlos Díaz** |  

# 5. Eventual connectivity strategies

## 5.1. Design



## 5.3. Flutter



## 5.3. Kotlin



# 6. Local storage strategies

## 6.1. Flutter



## 6.2. Kotlin



# 7. Multi-threading / Concurrency strategies

## 7.1. Flutter



## 7.2. Kotlin



## 8. Caching strategies

## 8.1. Flutter



## 8.2. Kotlin



# 9. Ethics video

The video is found in the S4 folder of this repository

Link video: EMPTY LINK

Link Canvas Video: EMPTY LINK

# 10. Invitation to the app

Firebase APK for Flutter: EMPTY LINK

Firebase APK for Kotlin: EMPTY LINK

# 11. Contribution Report

> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- Document micro-optimizations examples/suggestions on the App report.

- Enhance and fix various Kotlin features

- Fixed dependency injection bugs, some UI errors and other minor bugs

- Implement BQ #15 and expose it on the dashboard.

- Record ethics video

- Write my contribution report

## Daniel Diaz's Contributions:

- Record ethics video

- Write my contribution report

## Sara Cárdenas' Contributions:

- Identify and analyze micro-optimizations for the App Report

- Implement new feature and new view

- Do some minor fixes

- Write about Flutter strategies

- Design, justify and implement micro-optimizations for Flutter

- Implement business question #9

- Prepare the ethics video script and record my speech

- Write my contribution report

## Elkin Cuello's Contributions:

- Record ethics video

- Write my contribution report

## Wilmer Arévalo's contributions:

- Record ethics video

- Write my contribution report

## Carlos Díaz's contributions:

- Record ethics video

- Write my contribution report

