# 2. Value proposition

# 3. Design, implement and justify micro-optimization strategies within the app

# 7. List of all functionalities and design details:

## 7.1 Features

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

## 7.2 BQs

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

## 7.3 Eventual connectivity strategies

## 7.4 Local storage strategies

## 7.5 Multi-threading strategies

## 7.6 Caching strategies

# 9. App

## 9.1 APK link

# Ethics

# Contribution

> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- Document micro-optimizations examples/suggestions on the App report.

- Enhance and fix various Kotlin features

- Implement BQ #15

- Exposed BQ #15 to dashboard.

- Fixed dependency injection bugs

- Fix some UI errors and minor bugs

- Record ethics video

- Write my contribution report

## Daniel Diaz's Contributions:

- Record ethics video

- Write my contribution report

## Sara Cárdenas' Contributions:

- Prepare the ethics video script and record my speech

- Write my contribution report

## Elkin Cuello's Contributions:

- Record ethics video

## Wilmer Arévalo's contributions:

- Record ethics video

- Write my contribution report

## Carlos Díaz's contributions:

- Record ethics video

- Write my contribution report

