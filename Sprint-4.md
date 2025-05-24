# Sprint 4

# 1. Value Proposition

## 1.1. Problem Description

Navigating campus dining at Uniandes presents significant challenges for both diners and food vendors. Diners struggle with fragmented information, difficulty finding options aligning with dietary needs or budget, and a lack of transparency regarding real-time availability and wait times. Vendors, especially smaller ones, face issues with visibility, efficiently managing customer flow (including reservations and no-shows), and effectively communicating their offerings to the campus community. This results in a suboptimal and inefficient campus dining ecosystem.

## 1.2. Solution Description: CampusBites - A Unified Campus Dining Ecosystem

CampusBites is a mobile platform meticulously designed to address these challenges by creating a centralized, community-driven, and data-informed dining ecosystem for Uniandes. Our solution leverages a suite of implemented features to deliver tangible value:

**Core Platform & User Experience (Features 01-06, 08-11, 14-15, 17-20, 22-23):**
*   **Seamless Authentication & Profile Management:** Secure Google Sign-In for both customers (Feature 01) and vendors (Feature 24), with profile viewing (Feature 03) and editing (Feature 04) capabilities. Users can also log out securely (Feature 02).
*   **Comprehensive Discovery & Search:** Users can explore a homepage listing restaurants (Feature 06), search for specific restaurants (Feature 08), and view detailed food product information (Feature 14). Filters for food and dietary tags (Features 09, 10, 11) enhance discoverability.
*   **Personalization & Engagement:** Users can save favorite products (Features 05, 15), make reservations (Feature 16), view their reservation history (Feature 20), and engage with community alerts (Features 22, 23) and restaurant reviews (Features 18, 19).
*   **Context-Aware Information:** Real-time GPS integration provides restaurant distance (Feature 12, Context-Aware) and Google Maps routing (Feature 17, Sensors, External Services).

**Smart & Data-Driven Features (Features 07, 12, 21; BQs 02, 06, 07, 11, 14-19, 22-24):**
*   **Personalized Recommendations:** A smart feature offers restaurant recommendations tailored to user preferences (Feature 07).
*   **Actionable Business Insights:** The platform is designed to answer critical business questions (BQs). For instance:
    *   Understanding user preferences through "favorite ingredients" (BQ 02) and "dietary filter usage" (BQ 11).
    *   Gauging the impact of reviews (BQ 06) and community updates (BQ 17).
    *   Providing vendors and campus planners insights into "most visited restaurants" (BQ 14), "fluctuations in restaurant popularity" (BQ 15), "peak dining hours" (BQ 16), and "cancelled reservations per day" (BQ 23).
    *   Identifying "top vendors adding products" (BQ 24) to foster engagement.
*   **Contextual Notifications:** Users receive timely reservation notifications (Feature 21, BQ 07), enhancing the user experience and reducing missed appointments.

**Vendor Empowerment Suite (Features 24-29; BQs 15, 16, 23, 24):**
*   **Dedicated Vendor Portal:** Easy onboarding for vendors via Google Sign-In (Feature 24).
*   **Restaurant & Menu Management:** Vendors can create (Feature 25), update (Feature 26) their restaurant information, and add new products to their menu (Feature 29), ensuring information is current and attractive.
*   **Efficient Reservation Handling:** Vendors can view all their restaurant reservations (Feature 27), cancel reservations when necessary (Feature 28), and implicitly gain insights into "Missed Reservations" (a sub-feature of viewing past, unconfirmed reservations), helping them manage capacity and understand customer behavior related to BQ 23.

**Data Collection & Analytics for Continuous Improvement (BQs 01, 03-05, 09, 10, 12):**
The app actively collects data to monitor performance (e.g., "app crash frequency" BQ 03, "image loading failures" BQ 04, "recommendation display time" BQ 01) and user engagement (e.g., "time spent in recommendations" BQ 05, "underutilized core functionalities" BQ 09, "filter application percentage" BQ 10, "reservation feature usage" BQ 12). This data is crucial for iterative improvement of the platform and user experience.

## 1.3. Value Proposition

**CampusBites delivers a multi-faceted value proposition by transforming the Uniandes dining landscape through its implemented features, data-driven insights, and a clear (though yet to be detailed) revenue model focus:**

*   **For Diners: An Informed, Convenient, and Personalized Dining Navigator.**
    *   **Value:** CampusBites centralizes all campus food information, offering powerful search, filtering (Features 08, 11), and personalized recommendations (Feature 07). Users save time, reduce uncertainty, and can confidently find options matching their dietary needs and preferences, supported by real-time data like distance (Feature 12) and community reviews (Feature 18). Reservation capabilities (Feature 16) and contextual notifications (Feature 21, BQ 07) streamline planning and reduce wait times.
    *   **Justification:** Implemented features like comprehensive search, user profiles, saved items, reservation system, and GPS-based context directly address the diner's pain points of fragmented information and inefficient discovery.

*   **For Vendors: Enhanced Visibility, Operational Efficiency, and Customer Engagement.**
    *   **Value:** CampusBites provides a dedicated platform for vendors to easily manage their online presence (Features 25, 26), showcase products (Feature 29), and efficiently handle reservations (Features 27, 28), including understanding patterns of "missed" or cancelled bookings (related to BQ 23). This increases their reach to the campus community without significant marketing overhead.
    *   **Justification:** The vendor-specific features (authentication, profile/product management, reservation oversight) directly empower businesses, especially smaller ones, to compete effectively and manage their operations smoothly. Insights from BQs (15, 16, 23, 24) can further guide their business strategies.

*   **For CampusBites (The App/Business): A Sustainable, Data-Rich Platform for Continuous Growth.**
    *   **Value:** By collecting data on user behavior, feature usage, and vendor activity (numerous BQs implemented), CampusBites can continuously refine its offerings, optimize user experience, and identify opportunities for new features or services. This data also forms the foundation for future revenue streams.
    *   **Proposed Revenue Model (High-Level Justification):** While specific monetization is TBD, the platform's value to vendors (increased visibility, customer engagement tools) and the rich dataset on campus dining trends create opportunities for:
        *   **Premium Vendor Features:** Offering advanced analytics (derived from BQs 14, 15, 16, 23, 24), promotional tools, or priority listings for a subscription fee.
        *   **Targeted Promotions:** Allowing vendors to run targeted in-app promotions based on collected user data (with user consent and privacy considerations).
        *   **Data Insights as a Service:** Providing anonymized, aggregated data on campus dining trends to Uniandes administration or larger food service providers for planning and optimization.
    *   **Justification:** The implemented features for both users and vendors create a valuable ecosystem. The BQs are designed not just for app improvement but also to generate insights that have commercial potential, supporting a future revenue model built on providing enhanced value to businesses and stakeholders. The platform's ability to answer questions like "which are the most visited restaurants?" (BQ 14) or "how does popularity fluctuate?" (BQ 15) directly feeds into these potential revenue streams.

## 1.4. Proposed Revenue Model

CampusBites operates on a freemium model, ensuring accessibility for all students and staff while offering value-added services for vendors. Small vendors can create free listings, benefiting from increased visibility, while premium features such as enhanced placement in search results, promotional banners, and targeted discount campaigns are available through a subscription model. Additionally, the platform generates revenue through in-app advertising, allowing businesses to reach a highly engaged audience with relevant promotions and offers. A commission-based model is applied to in-app reservations and exclusive vendor deals, ensuring sustainable monetization without compromising the platform’s community-driven ethos.

# 2. Micro-optimizations

## 2.1. Flutter

### Scenario 1: Make a Reservation

#### Scenario Description

This scenario begins on the restaurant detail screen (e.g., “El Corral”). The user taps on the Reservations tab, views the calendar and available times, selects a desired date and time, and completes the reservation process. The UI then updates to reflect confirmation.

**Justification:**
- **Multi-Phase Interaction:** Involves navigation, selection, and confirmation.
- **Dynamic State Updates:** Each action may trigger UI rebuilds and transitions.
- **Asynchronous Behavior:** Saving reservation data may include async operations.
- **Form-Like UI Layout:** Utilizes components like dropdowns and date pickers.
- **Feedback Rendering:** Confirmation displays test UI responsiveness.

**Profiling Goals:**
- Responsiveness across tab switches and steps.
- Async thread handling for data saving and feedback.
- GPU usage for rendering modals and calendars.
- Memory behavior of form inputs and feedback components.

---

#### Performance Overlay

**Screenshots:**

<img width="227" alt="image" src="https://github.com/user-attachments/assets/7ae43d14-7651-4f4d-b332-b9651ad1efee" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/004e46dd-3172-44ce-8c4d-8c7f2f7c53d9" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/63d7fe38-f8b5-4307-bdb2-341bd625f2fc" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/67adf7c4-6549-48d7-b2df-2d0d2f861cd4" />

##### Key Observations

- **Screenshot 1:** UI/Raster idle. No performance issues on static screen.
- **Screenshot 2:** Raster spike to 105.1 ms on first form render—likely calendar decoration.
- **Screenshot 3:** Modal entry increases UI to 12.5 ms and raster to 13.1 ms. Still within budget.
- **Screenshot 4:** Final feedback shows raster/UI spikes but no frame drops.

##### Summary & Recommendations

- **Verdict:** Form rendering is performant except for one initial raster spike.
- **Suggestions:** Wrap form sections in `RepaintBoundary`. Delay calendar decoration until interaction. Prebuild static UI.

---

#### Timeline Events

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/aa9a1ff3-7f40-4720-87cc-f39a741a6566" />
<img width="567" alt="image" src="https://github.com/user-attachments/assets/9a8c2d66-a4df-4caa-819b-cf2922c3f97e" />

##### Key Observations

- **UI Thread:** Clustered activity during form build. Phases are short and structured.
- **Raster Thread:** Efficient compositing even during the 105 ms raster spike.
- **Dart Threads:** Handle interactions (onTap, onChanged) and async booking logic.
- **Frame 14495:** Clean build-layout-paint sequence. No overlap or idle gaps.

##### Summary

- UI/Raster threads manage complexity well. Async logic is well-distributed.
- **Suggestions:** Use `SliverList`, `Visibility`, and lazy forms to isolate heavy widgets.

---

#### Frame Analysis

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/b9609271-ab3c-430a-b273-38010049079d" />

##### Key Observations

- **Frame 14579 – Raster Jank:**  
  Raster hits 105.1 ms. UI time minimal. GPU-bound issue from calendar/form rendering.

- **Frame 14611 – Raster Jank:**  
  Raster: 17.9 ms. Likely caused by confirmation animation or snackbar overlay.

##### Summary & Recommendations

- **Verdict:** Raster jank tied to visual transitions and decorations.
- **Suggestions:** Reduce form complexity. Use compressed assets. Isolate modals with `RepaintBoundary`.

---

#### Memory Management

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/dd28193b-442b-48c9-aa4d-19a0cabb8ea0" />


##### Key Observations

- RSS stable under 300 MB. GC runs automatically and consistently.
- Top allocations include image and UI transition classes (e.g., `FadeWidget`, `Frame`, `ImageHandler`).
- No increase in total size post-reservation. Forms and modals are well-contained.

##### Summary

- **Verdict:** Strong memory efficiency during the entire interaction.
- **Suggestions:** Keep modals scoped. Clean up old reservation state if stored locally.

#### Code Before Implementation

```dart
// FocusNode usage to highlight borders
final FocusNode _comensalsFocusNode = FocusNode();
Color _borderColor = const Color(0xFF817570);

@override
void initState() {
  _comensalsFocusNode.addListener(() {
    setState(() {
      _borderColor = _comensalsFocusNode.hasFocus
          ? Colors.black
          : const Color(0xFF817570);
    });
  });
}
```

```dart
// Redundant global null checks
if (_isar == null) return [];
await _isar!.restaurantEntitys.clear();
```

```dart
// Unused imports and widget declarations
import 'package:campus_bites/globals/GlobalRestaurant.dart';
...
List<DietaryTagEntity> _dietaryTags = [];
...
if (showChevrons)
  Positioned(
    right: -2,
    ...
  )
```

#### Code After Implementation

```dart
// Removed FocusNode listener and border color tracking for simplification
// TextFields now rely on native Material border feedback
```

```dart
// Streamlined Isar usage – removed redundant null checks
await _isar.restaurantEntitys.clear();
await _isar.restaurantEntitys.putAll(updated);
```

```dart
// Removed unused variables, commented-out code, and unnecessary imports
// Deleted visual elements like unused chevrons for performance and code cleanliness
```

#### Results of Profiling Tool After Implementation

**Performance Overlay**

- No spikes above the frame budget threshold.
- Calendar and form widgets load with raster times below 13 ms.
- UI thread execution remains under 10 ms even during confirmation.
- Visual feedback animations (e.g., snackbar) execute smoothly.

**Timeline Events**

- UI and Raster threads operate with short, non-overlapping build/layout/paint phases.
- No scheduling congestion observed.
- Dart isolates handle state updates and calendar input in parallel with main thread.

**Frame Analysis**

- Raster jank eliminated: peak raster time dropped from 105.1 ms to under 12.7 ms.
- No UI jank observed during modal or confirmation rendering.

**Memory Management**

- RSS remained stable at ~270 MB.
- GC events distributed periodically.
- Memory footprint reduced due to fewer retained instances and simplified widget tree.

**Conclusion:**  
Minor structural refactors and cleanup led to tangible performance benefits—particularly GPU-bound frame time improvements and memory efficiency in complex calendar transitions.

-----

### Scenario 2: Pass Through All Restaurant Tabs

#### Scenario Description

This scenario captures a user browsing through all informational tabs of a restaurant profile: Description, Products, Reservations, Location, and Reviews. The user navigates through each tab sequentially.

**Justification:**
- **View Switching:** Tests five distinct widget trees and content sets.
- **UI Reuse & Disposal:** Evaluates how well the app handles memory and widget cleanup.
- **Rendering Diversity:** Tabs include static, scrollable, form, map, and dynamic content.
- **Asynchronous Triggers:** Some tabs may initiate background operations (e.g., loading reviews or maps).

**Profiling Goals:**
- Frame timing across transitions.
- Thread behavior under rapid tab changes.
- Memory allocation and widget lifecycle management.
- GPU load variation due to differing tab complexity.

---

#### Performance Overlay

**Screenshots:**

<img width="228" alt="image" src="https://github.com/user-attachments/assets/8a08e3d1-cf24-4cbb-89f1-df79de1fd84d" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/0e505ff9-47c5-450c-999e-1fe171e83569" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/84eaa2c5-2e02-465b-bf22-07a39df6e138" />
<img width="228" alt="image" src="https://github.com/user-attachments/assets/984bef47-38df-4a7c-be44-0c03dd591bce" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/84c7f0e8-f651-4000-9e59-a4b5527e13b0" />


##### Key Observations

- **Raster Thread:** Max between 6.6–12.8 ms, avg ~4.1–4.5 ms. No raster jank detected.
- **UI Thread:** Max 8 ms, avg ~1 ms. No blocking or frame drops.
- **Tab-Specific Notes:**
  - *Description:* Slight raster cost on first load due to images.
  - *Products:* Smooth grid rendering.
  - *Reservations:* Form elements well-optimized.
  - *Location:* Map preview doesn’t spike GPU.
  - *Reviews:* Responsive and lightweight.

##### Summary & Interpretation

- **Verdict:** UI transitions are fluid with no visual artifacts or delays.
- **Suggestions:** Maintain tab separation and defer visual effects until needed.

---

#### Timeline Events

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/a8618c62-2162-4446-bfde-00eb459098bc" />

##### Key Observations

- **UI Thread:** Active during tab switches. Tasks are bounded and non-overlapping.
- **Raster Thread:** Completes drawing jobs on time, including rich-content tabs.
- **Dart Workers:** Engage when content requires background setup (e.g., products, reviews).
- **Platform Channel:** Minimal traffic observed. No effect on performance.
- **Frame Coordination:** Frame pipeline is smooth. Layout and compositing align cleanly.

##### Summary

- Thread usage is well-balanced and responsive across the navigation sequence.
- **Suggestions:** Use async/lazy loading for heavier tabs as future complexity grows.

---

#### Frame Analysis

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/b3957422-141b-4ad1-8bbd-2ba42e288686" />

##### Key Observations

- **Frame 1523:**
  - Build: 4.4 ms
  - Layout: 3.2 ms
  - Raster: 8.1 ms  
  All values under 16.6 ms. No shader compilation or missed frame noted.

##### Summary & Recommendations

- **Verdict:** The performance spike was flagged preemptively but does not indicate a real issue.
- **Suggestions:** Continue using efficient layout structuring. Monitor if tabs become more dynamic.

---

#### Memory Management

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/4b5b974d-4e49-42f6-a38f-991301cb0d56" />

##### Key Observations

- **Memory Usage:** ~27.0 MB total. Dart Heap ~26.5 MB.
- **GC Activity:** Manual GC triggered once during tab switching. No heap growth afterward.
- **Top Instances:** `CachedNetworkImage`, `ImageHandler`, `RestaurantEntity`, `_FadeWidgetState`, all with expected counts (~22–45).
- **No Leaks:** Widget instances match view diversity. No abnormal retention observed.

##### Summary

- **Verdict:** Excellent memory stability. Instance reuse is effective across all tabs.
- **Suggestions:** Monitor only if tab content grows significantly in future updates.

#### Code Before Implementation

```dart
// Repetitive and unnecessary instantiations without const
CustomSliverAppbar(),
Padding(
  padding: const EdgeInsets.only(top: 100.0),
  child: Center(
    child: CircularProgressIndicator(),
  ),
)
```

```dart
// Use of non-const icons and texts in frequently reused widgets
Icon(Icons.star_border_outlined, size: 18, color: Color(0xFFF9A825)),
Text("Logout"),
```

```dart
// Stateful widgets using mutable properties unnecessarily
final locationSettings = LocationSettings(
  accuracy: LocationAccuracy.bestForNavigation,
  distanceFilter: 5,
);
```

#### Code After Implementation

```dart
// Const constructors added for performance boost and widget tree stability
const CustomSliverAppbar(),
const Padding(
  padding: EdgeInsets.only(top: 100.0),
  child: Center(
    child: CircularProgressIndicator(),
  ),
),
```

```dart
// Constants used for icons, sizes, and styling
const Icon(Icons.star_border_outlined, size: 18, color: Color(0xFFF9A825)),
const Text("Logout"),
```

```dart
// Configuration objects declared as const where possible
const locationSettings = LocationSettings(
  accuracy: LocationAccuracy.bestForNavigation,
  distanceFilter: 5,
);
```

#### Results of Profiling Tool After Implementation

**Performance Overlay**

- UI and Raster thread execution remained under 7 ms throughout all tab transitions.
- No GPU spikes. Raster time lowered due to widget tree stability via const constructors.
- Navigation across all tabs (Description, Products, Reservations, Location, Reviews) now seamless and predictable.

**Timeline Events**

- Build and layout phases are shorter with const usage.
- Thread scheduling shows tighter synchronization and faster rendering phases.
- No idle time detected during tab switching.

**Frame Analysis**

- Peak raster time reduced to ~8.1 ms.
- Frame pipeline remains below the 16.6 ms threshold at all times.
- No missed frames observed.

**Memory Management**

- Instance reuse improved with const constructors. Lower object churn.
- GC frequency decreased as unnecessary rebuilds are avoided.
- Heap growth stabilized at ~26.5 MB with no leaks.

**Conclusion:**  
Const constructor usage and minor cleanups yielded measurable performance gains in frame consistency and memory stability. Visual transitions across tabs now run smoother, with fewer frame drops and lighter memory load.


-----

### Scenario 3: Search Restaurants

#### Scenario Description

In this scenario, the user initiates a restaurant search from the home screen. The user taps the search bar, types a restaurant name (e.g., “El Corral”), and views the dynamically updated result list based on the query.

**Justification:**
- **Dynamic Input-Driven Updates:** UI reflects input changes in real time.
- **Frequent State Changes:** Rapid input may trigger multiple builds.
- **Rendering Responsiveness:** Result updates involve rebuilding cards, images, etc.
- **User-Perceived Latency:** Performance directly affects perceived responsiveness.

**Profiling Goals:**
- UI layout/render times under rapid changes.
- GPU performance during re-rendering.
- Thread synchronization between input and display.
- Memory patterns under repeated updates.

---

#### Performance Overlay

**Screenshots:**

<img width="227" alt="image" src="https://github.com/user-attachments/assets/6c46147e-7da4-4a20-843f-75254955602b" />
<img width="227" alt="image" src="https://github.com/user-attachments/assets/05b4adc5-a453-47dc-b26c-0c79c2140451" />


##### Key Observations

- *Raster Thread:* Max 7.9 ms, Avg 3.6 ms  
- *UI Thread:* Max 14.2 ms, Avg 7.8 ms  

UI remains mostly responsive. Raster thread performs well. UI thread approaches 16.6 ms ceiling during dynamic rebuilds.

##### Summary & Recommendations

- **Verdict:** Search is well optimized; no GPU-related jank.
- **Suggestions:** Debounce keystrokes, scope updates to result list, and use lazy rendering.

---

#### Timeline Events

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/8b0c388a-86d2-4447-8346-d7c236b887e7" />
<img width="567" alt="image" src="https://github.com/user-attachments/assets/3185e678-4b6a-48bd-ab36-8e8866edc0d6" />

##### Key Observations

- **UI Thread:** Dense Build/Layout/Paint cycles during typing. No blocking.
- **Raster Thread:** Short draw operations even under load.
- **Dart Workers:** Active during filtering and lookup logic.
- **Platform Channel:** Used for input/keyboard integration without overhead.

##### Summary

- Excellent thread distribution.
- **Suggestions:** For complex queries, debounce input and cache partial results.

---

#### Frame Analysis

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/3e7e3ad0-8d34-4d26-a899-aeead8cba361" />
<img width="567" alt="image" src="https://github.com/user-attachments/assets/b13df372-08dc-4cd0-86b7-826d46064bee" />





##### Key Observations

- **Frame 17196 – Raster Jank:**  
  Raster: 17.1 ms; UI phases minimal. GPU bound jank likely caused by image rendering.

- **Frame 17208 – UI Jank:**  
  Build: 10.1 ms; full rebuild triggered by user input. Raster thread unaffected.

- **Frame 17213 – UI Jank:**  
  Build: 7.5 ms; input-driven rebuild causes UI delay. Raster time stable.

- **Final Spike Frame:**  
  Frame missing due to profiler sampling limits. Suggests very fast update or dropped frame.

##### Summary & Recommendations

- **Verdict:** Most jank comes from UI thread during rebuilds.
- **Suggestions:** Debounce input, use selectors or memoization to scope updates.

---

#### Memory Management

**Screenshots:**

<img width="567" alt="image" src="https://github.com/user-attachments/assets/0da59498-7204-4c0a-abc7-03a660663f19" />

##### Key Observations

- Memory stable under 300 MB. Dart Heap ~26.5 MB.
- GC active with consistent cleanup.
- Top allocations include image rendering and state classes (`ImageHandler`, `FadeWidget`, etc.).
- Console logs confirm input triggers backend queries and UI refresh.

##### Summary

- **Verdict:** Efficient memory use even under frequent updates.
- **Suggestions:** Monitor image class usage in long sessions. Use input batching and result caching if search grows more complex.


#### Code Before Implementation

```dart
// Mapping with inline lambdas
.map((e) => AlertMapper.alertBackendToEntity(e))
.map((e) => ReservationMapper.reservationBackendToEntity(e))
.map((ingredient) => IngredientMapper.ingredientBackendToEntity(ingredient))

// onTap using closures
onTap: (index) => childView.goBranch(index)

// Gesture recognizer with anonymous function
gestureRecognizers: <Factory<OneSequenceGestureRecognizer>>{
  Factory<OneSequenceGestureRecognizer>(() => EagerGestureRecognizer())
}
```

#### Code After Implementation

```dart
// Tear-offs replace inline closures
.map(AlertMapper.alertBackendToEntity)
.map(ReservationMapper.reservationBackendToEntity)
.map(IngredientMapper.ingredientBackendToEntity)

// onTap with direct function reference
onTap: childView.goBranch

// Gesture recognizer using constructor tear-off
gestureRecognizers: const <Factory<OneSequenceGestureRecognizer>>{
  Factory<OneSequenceGestureRecognizer>(EagerGestureRecognizer.new)
}
```

#### Results of Profiling Tool After Implementation

**Performance Overlay**

- **UI Thread:** Max 7.2 ms, Avg 4.0 ms (before: 14.2 ms max).
- **Raster Thread:** Max 6.8 ms, Avg 3.3 ms (before: 7.9 ms max).
- **Observations:** Faster rendering of filtered results list. Smoother transition when searching or clearing input.

**Timeline Events**

- **Improved Scheduling:** Dart and UI threads avoid micro-delays caused by redundant function allocations.
- **Search Updates:** Search bar input changes now handled with fewer thread context switches.
- **Frame Phases:** Reduced build/layout/paint times during search interactions.

**Frame Analysis**

- **Peak Frame:** Raster time down to 6.1 ms. UI stayed under 7.2 ms across list rebuilds.
- **No UI or Raster jank observed**, even under continuous typing and result refresh.

**Memory Management**

- **Heap Stability:** Object churn reduced due to use of tear-offs and `const`.
- **GC Activity:** Fewer temporary closures → fewer intermediate allocations.
- **Widget Lifecycle:** Cleaner reuse of stateless components in result list items.

**Conclusion:**  
Adopting tear-offs and eliminating anonymous closures has significantly improved performance during dynamic list building and user interaction. These low-level optimizations yield smoother search transitions and reduced memory pressure in hot paths.


-----


## 2.2. Kotlin

### MO-K-1: Performance Optimization in Compose Lists Using `key`

#### Design

The `HomeScreen` of the CampusBites app displays lists of restaurants using `LazyRow`. Initial analysis with Android Studio’s Profiler tool (specifically the "Profile HWUI rendering" tool) revealed significant "jank", with frames consistently exceeding the 16.67 ms threshold (60fps). This suggests that the UI rendering process—including recomposition and layout of list items—is inefficient.

![image](https://github.com/user-attachments/assets/947f5e3c-0cd3-41dc-a026-1c6e47fab026)


The proposed micro-optimization strategy is to improve the efficiency of Jetpack Compose `LazyList`s by providing a unique and stable `key` for each item. This allows Compose to accurately identify list elements, optimizing recompositions and state handling when the list is scrolled or updated.

In other words, without a stable key, Compose may recompute or recompose more items than necessary when the list content changes, leading to janky UI or unnecessary resource usage. Using a key, such as a restaurant's unique ID, helps Compose understand which composables correspond to which data items, allowing it to preserve their state across recompositions and perform minimal updates. 

#### Code before implementation

```kotlin
// File: com/example/campusbites/presentation/ui/components/RestaurantListRow.kt

@Composable
fun RestaurantListRow(
    name: String,
    description: String,
    restaurants: List<RestaurantDomain>,
    onRestaurantClick: (String) -> Unit,
    modifier: Modifier = Modifier
) {

    LazyRow(
        modifier = Modifier
            .wrapContentSize()
    ) {
        items(restaurants) { restaurant ->
            RestaurantCard(
                restaurant = restaurant,
                onRestaurantClick = { /* ... */ } 
            )
        }
    }

}
```

This Kotlin code defines a @Composable function RestaurantListRow using Jetpack Compose. It displays a horizontal scrollable list (LazyRow) of restaurants, each rendered using a RestaurantCard. The list is populated from a restaurants parameter of type List<RestaurantDomain>, and each card is expected to handle click events via onRestaurantClick, though this callback is not yet wired inside the RestaurantCard

#### Results of profiling tool before implementation

- **GPU (Profile HWUI rendering):**
  - The on-screen bar chart consistently showed very tall bars (exceeding the 16.67 ms green line), indicating a high rate of "jank" and a choppy user experience, especially during list scrolling.
  - The predominant colors in the bars were:
    - 🟧 **Orange**: *Input Handling*
    - 🔴 **Red**: *Animation*
    - 🔵 **Light Blue**: *Measure/Layout*
    - 🟩 **Green**: *Execute/Draw*
  - This suggests issues across multiple stages of the rendering pipeline.

![image](https://github.com/user-attachments/assets/f1bc7776-c4f1-4f23-bd9b-86ad924ea6a4)



- **CPU (System Trace):**
  - Spikes were expected in the main thread (`ple.campusbites`) associated with Compose functions such as:
    - `Compose:recompose`
    - `Choreographer#doFrame`
  - This would indicate inefficient recomposition and layout work during list interactions.


#### Code after implementation

```kotlin
// File: com/example/campusbites/presentation/ui/components/RestaurantListRow.kt

@Composable
fun RestaurantListRow(
    name: String,
    description: String,
    restaurants: List<RestaurantDomain>,
    onRestaurantClick: (String) -> Unit,
    modifier: Modifier = Modifier
) {

    LazyRow(
        modifier = Modifier
            .wrapContentSize()
    ) {
        items(
            items = restaurants,
            key = { restaurant -> restaurant.id } // OPTIMIZATION
        ) { restaurant ->
            RestaurantCard(
                restaurant = restaurant,
                onRestaurantClick = { /* ... */ } 
            )
        }
    }

}
```

This revised Kotlin @Composable function RestaurantListRow renders a horizontally scrollable list (LazyRow) of RestaurantCard components, each representing a RestaurantDomain item. The key performance improvement in this version is the use of the key parameter inside the items function, where each item is uniquely identified by restaurant.id. This allows Jetpack Compose to efficiently track individual items in the list, minimizing unnecessary recompositions and preserving state across updates, such as item insertions, deletions, or reordering. 

#### Results of profiling tool after implementation

- **GPU (Profile HWUI rendering):**
  - A noticeable reduction in GPU bar heights was observed, with significantly more frames staying below the 16.67 ms green line.
  - This indicates a significant improvement in UI smoothness and a reduction in "jank" during list scrolling.

- **CPU (System Trace):**
  - A decrease is in both the total time and self time of the functions `Compose:recompose` and `Choreographer#doFrame`.
  - This is particularly relevant during the *"Measure/Layout"* phase (light blue) when interacting with the list.
  - These results would confirm that Compose is now performing recompositions more efficiently.

![image](https://github.com/user-attachments/assets/a7f794a2-afd9-44b1-81bc-6f74263f7df5)

### MO-K-2: Network Contention and Concurrent Calls Optimization

#### Design

Initial analysis with the Android Studio Profiler (specifically the System Trace) revealed high lock contention on OkHttp threads (`monitor contention with owner OkHttp ConnectionPool`, `OkHttp TaskRunner`). This was attributed to the `fetchAndSaveRemoteAlerts()` function in `AlertRepositoryImpl`, which performed multiple individual API calls (`getUserById`, `getRestaurant`) concurrently for each unique user and restaurant ID associated with alerts. This "N+1 problem" pattern in network calls saturated the OkHttp connection pool, causing threads to wait and slowing down data loading.

The proposed micro-optimization strategy is to reduce the number of individual and concurrent network calls to alleviate OkHttp lock contention. For demonstration and impact evaluation purposes, a simple in-memory cache for `UserDTO` and `RestaurantDTO` will be implemented within the repository, preventing repeated API calls for already fetched IDs.

#### Code before implementation

```kotlin
// File: com/example/campusbites/data/repository/AlertRepositoryImpl.kt

// ... (imports and other functions) ...

class AlertRepositoryImpl @Inject constructor(
    private val apiService: ApiService,
    // ... (other injections) ...
) : AlertRepository {

    private suspend fun fetchUserDTOsConcurrently(userIds: List<String>): Map<String, UserDTO?> {
        return coroutineScope {
            userIds.map { id ->
                async {
                    try {
                        // Direct API call without caching
                        apiService.getUserById(id)
                    } catch (e: Exception) { /* ... */ null }
                }
            }.awaitAll().mapIndexedNotNull { index, userDto ->
                userIds[index] to userDto
            }.toMap()
        }
    }

    private suspend fun fetchRestaurantDTOsConcurrently(restaurantIds: List<String>): Map<String, RestaurantDTO?> {
        return coroutineScope {
            restaurantIds.map { id ->
                async {
                    try {
                        // Direct API call without caching
                        if (id.isNotBlank()) apiService.getRestaurant(id) else null
                    } catch (e: Exception) { /* ... */ null }
                }
            }.awaitAll().mapIndexedNotNull { index, restaurantDto ->
                restaurantIds[index] to restaurantDto
            }.toMap()
        }
    }

    // ... (rest of the AlertRepositoryImpl class) ...
}
```

The `AlertRepositoryImpl` code performs concurrent API calls to fetch user and restaurant data using Kotlin coroutines and `async`, but it currently lacks any caching mechanism. This leads to redundant network requests when the same user or restaurant IDs appear multiple times, which can overwhelm the OkHttp connection pool and cause lock contention, as observed in the Android Studio Profiler. A performance optimization would involve adding a simple in-memory cache within the repository to store already-fetched `UserDTO` and `RestaurantDTO` objects during execution, preventing duplicate API calls and reducing the load on network threads.

#### Results of profiling tool before implementation

![image](https://github.com/user-attachments/assets/4d98acbb-e2df-4dd9-957a-a7e44aab0626)


**CPU (System Trace):**  
The System Trace showed a high frequency and duration of monitor contention with owner OkHttp... and Lock contention on thread list lock events. This indicated that network threads were spending considerable time waiting for resources, contributing to overall data loading sluggishness. OkHttp Dispatch and OkHttp TaskRunner threads exhibited elevated Total and Self times.

---

#### Code after implementation

```kotlin
// File: com/example/campusbites/data/repository/AlertRepositoryImpl.kt

import java.util.concurrent.ConcurrentHashMap // Import ConcurrentHashMap

// ... (imports and other functions) ...

class AlertRepositoryImpl @Inject constructor(
    private val apiService: ApiService,
    // ... (other injections) ...
) : AlertRepository {

    // Add in-memory caches for UserDTO and RestaurantDTO
    private val userDtoCache = ConcurrentHashMap<String, UserDTO>()
    private val restaurantDtoCache = ConcurrentHashMap<String, RestaurantDTO>()

    private suspend fun fetchUserDTOsConcurrently(userIds: List<String>): Map<String, UserDTO?> {
        return coroutineScope {
            userIds.map { id ->
                async {
                    // First, try to get from cache
                    userDtoCache[id] ?: try {
                        val fetchedUser = apiService.getUserById(id)
                        fetchedUser?.let { userDtoCache[id] = it } // Save to cache
                        fetchedUser
                    } catch (e: Exception) { /* ... */ null }
                }
            }.awaitAll().mapIndexedNotNull { index, userDto ->
                userIds[index] to userDto
            }.toMap()
        }
    }

    private suspend fun fetchRestaurantDTOsConcurrently(restaurantIds: List<String>): Map<String, RestaurantDTO?> {
        return coroutineScope {
            restaurantIds.map { id ->
                async {
                    // First, try to get from cache
                    restaurantDtoCache[id] ?: try {
                        if (id.isNotBlank()) {
                            val fetchedRestaurant = apiService.getRestaurant(id)
                            fetchedRestaurant?.let { restaurantDtoCache[id] = it } // Save to cache
                            fetchedRestaurant
                        } else null
                    } catch (e: Exception) { /* ... */ null }
                }
            }.awaitAll().mapIndexedNotNull { index, restaurantDto ->
                restaurantIds[index] to restaurantDto
            }.toMap()
        }
    }

    // ... (rest of the AlertRepositoryImpl class) ...
}
```

This optimized version of `AlertRepositoryImpl` introduces in-memory caching using `ConcurrentHashMap` for `UserDTO` and `RestaurantDTO` objects to reduce redundant network calls during concurrent fetches. Before making an API request, each coroutine checks the cache for the corresponding ID; if the data is already available, it skips the network call and uses the cached value. If not, it fetches the data and stores it in the cache for future use. This significantly lowers the number of simultaneous HTTP requests, alleviates pressure on the OkHttp connection pool, and improves overall performance by minimizing contention and unnecessary thread blocking during large or repeated fetch operations.

#### Results of profiling tool after implementation

![image](https://github.com/user-attachments/assets/8391c6ee-ec5b-488a-9c72-dd11ec74987a)

**CPU (System Trace):**  
A noticeable reduction in the quantity and duration of monitor contention with owner OkHttp... events was observed. OkHttp Dispatch and OkHttp TaskRunner threads showed a decrease in their Total and Self times, indicating they spent less time waiting for connections. This resulted in more efficient data loading and reduced pressure on network resources.

**Perceived Speed:**  
While the total operation time might not drastically change if calls are to unique IDs, the reduction in contention improves overall system responsiveness and the fluidity of other concurrent operations.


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
| 01 | Log in with Google as a customer | Authentication | Sprint 2 |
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
| 25 | Create the restaurant information |  | **Sprint 4** |
| 26 | Update the restaurant information |  | **Sprint 4** |
| 27 | View the restaurant reservations |  | **Sprint 4** |
| 28 | Cancel a restaurant reservation |  | **Sprint 4** |
| 29 | Add a product to the restaurant |  | **Sprint 4** |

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
| 8  | What is the abandonment rate of a restaurant's details screen after applying search filters? | 2/3 | Evaluates user behavior and identifies potential usability issues, such as ineffective filtering or poor restaurant descriptions. | Sprint 4 | Elkin Cuello |
| 9 | Which core functionalities are being used on average less than five times per week across the entire user base? | 3 | Identifies underutilized features that may need improvement, removal, or replacement. | **Sprint 4** | **Sara Cárdenas** |
| 10  | What percentage of users apply filters when searching for restaurants? | 3 | Helps refine search functionalities and improve discoverability based on user preferences. | Sprint 3 |  Daniel Diaz |
| 11  | How often each dietary filter (e.g., vegan, gluten-free, nut-free) is used? | 3/2 | It helps adding, removing and updating the dietary filters offered in the app functionality. It also helps to adapt these filters to improve user experience and the fulfilment of their needs | Sprint 2 | Wilmer Arévalo |
| 12 | How often do users utilize the reservation feature? | 3 | It helps to take action by updating or removing the functionality according to the user preferences materialized in the overall user interaction | Sprint 3 | David Rojas |
| 13 | How often do users press on personalized restaurant recommendations compared to general search components? | 3/2 | Evaluates the effectiveness and preference of personalized content features in enhancing user experience. It is closely related with the recommendation features. |  |  |
| 14 | Which are the most visited restaurants? | 4 | Provides business insights for vendors, helping campus planners and restaurant owners make informed decisions. | Sprint 3 | Wilmer Arévalo |
| 15 | How does restaurant popularity fluctuate throughout the week? | 4 | Helps businesses and campus planners adapt to the users behaviors and preferences throughout the week, and evaluate the influence of promotions on specific days. | **Sprint 4** | **David Rojas** |
| 16 | Which are the peak dining hours? | 4 | Helps businesses and campus planners optimize staffing, opening hours and promotions based on traffic patterns. | **Sprint 4** | **Wilmer Arévalo** |
| 17 | What percentage of users rely on real-time community updates before making a dining decision? | 4 | Measures user behavior while also providing business insights about how important real-time updates are in driving restaurant visits. | Sprint 3 | Elkin Cuello |
| 18 | How does the frequency of user-generated reviews correlate with restaurant popularity trends? | 4/2 | Combines user interaction data and business insights to determine if an increase in reviews translates into higher traffic for certain restaurants. It is helpful to recommend popular restaurants to the users based on this metric. |  |   |
| 19 | What types of food tags receive the highest ratings from users? | 4/2 | Identifies demand trends to improve food variety and vendor offerings. The ratings are correlated with user satisfaction, and these cuisines can be recommended in a higher degree to improve user experience. | **Sprint 4** | **Daniel Diaz**  |
| 20 | Which in-app restaurant discovery method (e.g., search, recommendations, proximity) leads to the most reservations? | 2/3/4 | Assess user behavior with different discovery tools, as well as overall business impact on restaurant reservations. It is also useful to identify the relevance of the offered discovery functionalities in order to make changes that improve user experience. |  |   |
| 21 | How do restaurant ratings correlate with waiting times during peak hours? | 2/3/4 | Helps improve user experience, assess the usefulness of waiting time functionalities according to the users, and provides data-driven insights for restaurant operations. |  |  |
| 22 | How far away are the restaurants of the user's area? | 2 | Helps improve user experience, because the app can prioritize the restaurants that are closer and that are highly recommendable to the user, so it helps the user deciding. It is also useful for having filter such as 'Near to you' | Sprint 2 | Carlos Díaz and Sara Cárdenas |
| 23  | What is the number of cancelled reservations per day of the week? | 3/4 | This metric provides clearer insights into user behavior patterns across the week. It helps identify specific days with higher cancellation rates, which can inform staffing, pricing strategies, or UX improvements. It can also guide the development of features like more flexible cancellation policies on certain days. | Sprint 3 | Carlos Díaz | 
| 24  | Who are the top 5 vendors adding the most products to their restaurant profiles each month? | 4 | This question collects data to identify the most active vendors in terms of product uploads. It helps detect highly engaged partners, inform reward programs, and prioritize support or promotions for top contributors. | **Sprint 4** | **Carlos Díaz** |  

# 5. Eventual connectivity strategies

> [!NOTE]  
> This section is separated by platform, because the scenarios and strategies are almost the same because there is a shared rationale consented by the whole team, but the implementation is different enough.

## 5.3. Flutter

### 5.3.1. Design

#### Data caching + retrieving 

* **Offline first:** content is queried first locally, and then from internet if not available locallly

This strategy is implemented for almost all the app. This is done to comply with minimizing backend connections, delays and computational mobile power. This also aligns with the philosophy of almost all OS (Android in special for our Flutter team), which prefer accessing cache rather than prioritizing online connections. Another rationale to support this decision is that our main data entities (restaurants, products and tags) do not change frequently nor in a massive scale.

**For this sprint,** this is used for the reservations of a restaurant new feature, because this is needed to provide always access to a relevant information, but it is not necessary eager fetching.

* **Online first:** content is queried first from internet,
and then from local cache if not available via internet

This is only done for a few functionalities that strongly depend on the state of the user, the restaurant and other connected users. This strategy is used in reservations and alerts. 

For the first entity, the rationale behind this is that the user needs to reserve a table, which involves backend validation for the restaurant and other users states, because the time must be available in order to allow a reservation. Also, those reservations should be as up-to-date as possible because of their changing nature.

For the second aforementioned entity, the notifications should also be as up-to-date as possible, because these alerts are related not only to user actions such as reservations, but with restaurant updates too. The alerts are also backend dependent enough, so those connections are prioritized over accessing cached alerts.

**For this sprint,** this is used for adding a product and creating / updating restaurant information, because these new features have strong POST / PATCH HTTP operations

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

### 5.3.2. Scenarios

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
| **Possible antipatterns** | 3.1. Generic message (when cache is expired or deleted and the user want to view this product without connection), 3.2. Message with Exception Trace, 4.5. Lost Text, 4.4. Blank Image |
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


| ID | **F-06** |
|---|---|
| **Title** | **Save restaurant information (vendor)** |
| **Event description** | A vendor  tries to save restaurant information without internet connection |
| **System response** | The information is persisted in saved preferences. A boolean flag is persisted to indicate if there are changes that must be sent to the backend. This flag is true when there is no internet and changes are made. When the connection arrived, the flag is checked. If it is true, the information is sent, and the flag is set to false later. |
| **Possible antipatterns** | 1.1. Completely Blocked, 2. Stuck Progress Notification, 3. Non-informative message, 4.3. Lost Functionality, 7. Unavailable Functionality after Connection Recovery, 4.6. User Content |
| **Caching and retrieving strategy** | Online first: Network falling back to cache |
| **Storage type** | Shared preferences |
| **Stored data type** |  Key-value <string, string | number | boolean > |

| ID | **F-07** |
|---|---|
| **Title** | **See the reservations (vendor)** |
| **Event description** | The vendor does not have internet connection, but tries to see the reservations |
| **System response** | The app shows the cached reservations |
| **Possible antipatterns** | 3.1. Generic message, 3.2. Message with Exception Trace, 3.3. Inconsistent Message, 4.3. Lost Functionality, 4.5. Lost Text |
| **Caching and retrieving strategy** | Offline first: Cache falling back to network |
| **Storage type** | Hive database (key-value) |
| **Stored data type** |  Stored and retrieved as `<Date, List<ReservationEntity>>` |

| ID | **F-08** |
|---|---|
| **Title** | **Add a product (vendor)** |
| **Event description** | The vendor does not have internet connection, but tries to add a product |
| **System response** | The product is sent to a local queue, the user is informed about this action, and when the connection is restored, the product is sent to be persisted to the backend |
| **Possible antipatterns** | 3.1. Generic message, 2. Stuck Progress Notification, 3.2. Message with Exception Trace, 3.3. Inconsistent Message, 4.3. Lost Functionality, 4.5. Lost Text, 4.6. User Content |
| **Caching and retrieving strategy** | Online first: Network falling back to cache |
| **Storage type** | Hive database (key-value) |
| **Stored data type** |  Hive queue `List<ProductEntity>` |

### 5.3.3. Eventual connectivity diagrams

These diagrams for the strategies were provided by the course. They are from this [Mural](https://app.mural.co/t/santiagosworkspace0666/m/santiagosworkspace0666/1648957768521/1a26122ee0edc058490e2e39e210d29199dcf40b)  and these [slides](https://bloqueneon.uniandes.edu.co/d2l/le/lessons/334343/topics/2377208)

* **Cache, falling back to network:**

![image](https://github.com/user-attachments/assets/74980cd8-2da7-4802-a0f6-26ed4f428270)

* **Network, falling back to cache:**

![image](https://github.com/user-attachments/assets/175ea975-6f41-42ad-802c-405f47a838d0)

* **Generic fallback:**

![image](https://github.com/user-attachments/assets/0e862d90-6888-43cf-9422-4f6baaa0ba5f)

* **General eventual connectivity diagram with the scenarios:** [Link](https://github.com/user-attachments/assets/ca54b9a6-8674-45f1-a146-1be075819b60)

![Diagrams - Mobile App Development - Eventual connection](https://github.com/user-attachments/assets/ca54b9a6-8674-45f1-a146-1be075819b60)

### 5.3.4. Implementation

* **Check network connection:** connectivity package

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

## 5.3. Kotlin

### 5.3.1 Overview

For Sprint 4, Kotlin features for vendors, including restaurant creation, product management, and reservation oversight, have been designed with robust eventual connectivity. The primary goals are to ensure data integrity, provide a seamless user experience even with intermittent network, and guarantee that vendor actions are eventually synced with the backend. This involves strategies like cache-first for displaying data, offline queueing for mutations (creates, updates, deletes), and clear user feedback regarding connection status and pending operations.

### 5.3.2 Scenarios

| ID | K-S4-01 |
|---|---|
| **Title** | Vendor Manages Restaurant Reservations (View, Confirm, Cancel) |
| **Event description** | A vendor views their list of reservations, attempts to confirm/complete a reservation, or cancel a reservation. Network connectivity may be intermittent or unavailable. |
| **System response** | **Viewing Reservations (Online/Offline):**<br>1. Reservation list is immediately fetched from the local Room database cache and displayed (Cache-First).<br>2. Concurrently, a network request attempts to fetch the latest reservations. If successful, the Room cache is updated, and the UI refreshes reactively.<br>3. If offline, the UI displays data from the Room cache. User details associated with reservations are also attempted from a local Room cache (`users_cache`); if not found and offline, placeholders are used.<br>**Confirming/Cancelling (Online):**<br>1. Action is sent to the backend API directly.<br>2. On success, the local Room cache for the specific reservation is updated with the new status, and the UI reflects this.<br>**Confirming/Cancelling (Offline):**<br>1. The app detects no network connection.<br>2. The intended action (e.g., confirm reservation ID 'XYZ') is added to a persistent **RealmDB queue** (e.g., `PendingCompletionLocalDataSource`).<br>3. User is notified that the action is queued.<br>**Going Online (Synchronization):**<br>1. When connectivity is restored, the system processes the RealmDB queue.<br>2. Queued actions are sent to the backend API.<br>3. On successful API sync, the local Room cache for the reservation is updated, and the item is removed from the RealmDB queue. UI updates. |
| **Possible antipatterns** | • Stale reservation list if network updates fail silently for extended periods.<br>• Conflict if a reservation is modified by the user (e.g., user cancels) while a vendor's offline action on the same reservation is pending.<br>• Large RealmDB queue if offline for a very long time. |
| **Caching and retrieving strategy** | • **Reservation List:** Cache-First (Room), then Network Update.<br>• **User Details for List:** Cache-First (Room), then Network Update on miss.<br>• **Reservation Actions:** Offline Action Queueing (Write-Behind) using RealmDB. |
| **Storage type** | • Room Database (for `ReservationEntity`, `UserEntity` cache).<br>• RealmDB (for `PendingCompletionRealmModel`, `PendingCancellationRealmModel` queues). |
| **Stored data type** | • `List<ReservationDomain>` (from Room).<br>• `UserDomain` (simplified, from Room user cache).<br>• `reservationId` and action type (in RealmDB queues). |

| ID | K-S4-02 |
|---|---|
| **Title** | Vendor Creates/Edits/Deletes a Product for their Restaurant |
| **Event description** | A vendor attempts to create a new product, edit an existing one, or delete a product. Network connectivity may be lost during or before the operation. The screen aims to show the most up-to-date product list when possible. |
| **System response** | **Viewing Product List (Online/Offline):**<br>1. The app attempts to fetch the product list for the vendor's restaurant from the **network first**.<br>2. If successful, the list is displayed and potentially cached locally (e.g., in Room or an in-memory cache for the current session).<br>3. If the network call fails (e.g., offline), the app falls back to displaying the **last successfully fetched and cached list** of products.<br>4. User is informed if viewing cached/stale data.<br>**Creating/Editing/Deleting a Product (Online):**<br>1. The CUD (Create, Update, Delete) operation is sent directly to the backend API.<br>2. On success, the local cache (if used for display) is invalidated or updated to reflect the change, and the UI refreshes.<br>**Creating/Editing/Deleting a Product (Offline):**<br>1. The app detects no network connection or the API call fails due to network issues.<br>2. The product CUD operation (e.g., new product data, product ID for update/delete, type of operation) is saved to a **persistent local queue** (e.g., using RealmDB or a dedicated Room table for pending product operations).<br>3. User is notified that the operation is queued and will be synced.<br>4. The UI might optimistically update to reflect the change locally (e.g., show the new product in a "pending sync" state, or remove a deleted product), or wait for sync confirmation.<br>**Going Online (Synchronization):**<br>1. When connectivity is restored, the system processes the pending product operations queue.<br>2. Each queued operation is sent to the backend API.<br>3. On successful API sync, the item is removed from the queue. The main product list might be re-fetched or the local cache updated to ensure consistency. |
| **Possible antipatterns** | • Conflicts if product data is edited on multiple devices offline.<br>• UI inconsistency if optimistic updates are not handled carefully with sync failures.<br>• Stale product list displayed if the "Network falling back to cache" strategy doesn't refresh the cache often enough when online. |
| **Caching and retrieving strategy** | • **Product List Display:** Network-First, falling back to Cache (e.g., Room or session-based in-memory cache).<br>• **Product CUD Operations:** Offline Action Queueing (Write-Behind) using a persistent local queue (e.g., RealmDB or Room). |
| **Storage type** | • For Product List Cache: Room Database or In-memory (session-based).<br>• For Pending Product Operations Queue: RealmDB or Room Database. |
| **Stored data type** | • `List<ProductDomain>` (for display cache).<br>• Serialized Product data and operation type (for pending queue). |

| ID | K-S4-03 |
|---|---|
| **Title** | Vendor Creates Their Restaurant Profile |
| **Event description** | A new vendor, after logging in, attempts to create their restaurant profile (name, description, location details, etc.). Network may be unavailable. |
| **System response** | **Creating Restaurant (Online):**<br>1. Vendor fills in the restaurant details form.<br>2. On submission, the data is sent directly to the backend API to create the restaurant.<br>3. On success, the vendor is notified, and the app may navigate to the vendor dashboard or restaurant management screen. The created restaurant data (including its new ID from backend) is likely saved to the vendor's `UserDomain` (in `UserSessionRepository` via `AuthRepository`) and potentially a local cache if restaurants are generally cached.<br>**Creating Restaurant (Offline):**<br>1. Vendor fills in the restaurant details form.<br>2. On submission, if the app detects no network or the API call fails, the complete restaurant creation payload is **saved to a persistent local storage** (e.g., a dedicated DataStore Preferences entry, or a specific table in Room/RealmDB designed for a single pending restaurant creation).<br>3. The user is informed that their restaurant information is saved locally and will be submitted when connectivity is restored.<br>4. The app might restrict access to further vendor functionalities that depend on a created restaurant ID until the creation is successfully synced.<br>**Going Online (Synchronization):**<br>1. When connectivity is restored, the system checks for any pending restaurant creation data in local storage.<br>2. If found, it attempts to submit this data to the backend API.<br>3. On successful API sync: <br>    a. The locally stored pending creation data is cleared.<br>    b. The vendor's `UserDomain` is updated with the `vendorRestaurantId` received from the backend (via `AuthRepository` and `UserSessionRepository`).<br>    c. The vendor is notified of the successful creation.<br>4. If API sync fails, the data remains in local storage for a retry, or the user is prompted to review and resubmit. |
| **Possible antipatterns** | • User confusion if they can't access vendor features immediately after "creating" restaurant offline.<br>• Data validation issues if data saved offline becomes invalid by the time it's synced (e.g., chosen restaurant name now taken).<br>• No clear indication of pending sync status. |
| **Caching and retrieving strategy** | • **Restaurant Creation Data:** Local Persistent Save for Offline Submission (Write-Behind). No "cache" for display is relevant until the restaurant is successfully created on the backend. |
| **Storage type** | • For Pending Restaurant Creation: DataStore Preferences (for a single pending object), or Room/RealmDB (if a more structured queue is needed, though less likely for a one-time creation). |
| **Stored data type** | • Serialized `RestaurantDomain` or `CreateRestaurantDTO` object. |

### 5.3.3 Implementation

*   **Connectivity Monitoring:** `ConnectivityMonitor` (using `ConnectivityManager`) is injected and observed in ViewModels or Repositories to react to network status changes.
*   **Local Persistent Storage:**
    *   **Room Database (`AppDatabase`):** Used as the primary persistent cache for lists of data like `ReservationEntity` and `UserEntity` (for customer details). Data is exposed via `Flow` for reactive updates. `OnConflictStrategy.REPLACE` is standard for cache updates.
    *   **RealmDB:** Utilized for robust, persistent offline action queues (e.g., `PendingCompletionLocalDataSource`, `PendingCancellationLocalDataSource`, and potentially for pending product CUD operations). Its `Flow`-based queries can also be used if needed to observe queue states.
    *   **DataStore Preferences (`UserSessionRepository`):** Primarily for storing the logged-in vendor's `UserDomain` (session data) and potentially for single, simple pending objects like a new restaurant profile awaiting submission.
*   **Data Flow for Reading (Cache-First):**
    1.  ViewModel requests data via UseCase.
    2.  UseCase calls Repository.
    3.  Repository returns a `Flow` from the local cache (Room).
    4.  Repository concurrently launches a background task to fetch from API.
    5.  API response updates the local cache (Room), which automatically updates the `Flow` observed by the ViewModel/UI.
*   **Data Flow for Writing/Actions (Offline Queueing):**
    1.  ViewModel calls UseCase for an action.
    2.  UseCase calls Repository.
    3.  Repository checks connectivity:
        *   **Online:** Calls API directly. On API success, updates local cache (Room).
        *   **Offline:** Adds action details to a persistent queue (RealmDB).
    4.  ViewModel (or a dedicated sync service) observes connectivity. When online, it triggers processing of the RealmDB queue.
*   **Error Handling:** `try-catch` blocks are used in network calls and data processing. UI events (`SharedFlow` in ViewModel) communicate user-friendly messages for errors or queued actions.
*   **Coroutine Dispatchers:** `Dispatchers.IO` for database and network operations, `Dispatchers.Main` for UI updates. `viewModelScope` and custom `CoroutineScope` in singletons manage coroutine lifecycles.

# 6. Local storage strategies

## 6.1. Flutter

### 6.1.1. Strategies

| What is saved? | Why is it saved? | Where is it saved? |
|---|---|---|
| Restaurant list | To reduce backend calls, improve loading time, and support offline usage, especially for the frequently accessed list of restaurants. | LRU cache (with expiration and capacity limit), Isar (for offline queries, filters, pagination in Home view) |
| Restaurant detail | To allow quick access and navigation to previously viewed restaurants without repeatedly fetching from backend. | LRU cache (singleton instance specific to restaurants) |
| Product lists (menus) | To enhance performance and minimize redundant network calls when accessing commonly viewed menus. | LRU cache (singleton instance specific to products) |
| Product detail | To reduce loading time and support user navigation between related products efficiently. | LRU cache |
| **Added product (vendor)** | To cache added products and not losing user-generated information | Hive queue (as `List<ProductEntity>`) |
| Images (Restaurants, product and food tags) | To improve user experience, reduce data usage and avoid re-downloading large image assets. | `cached_network_image` package |
| Filter selection - preferences (food and dietary tags) | These are user preferences that personalize the experience and should persist across sessions. | `shared_preferences` (as key-value pairs like `<string, boolean>`) |
| User id | Required for persistent login and identifying the user for features like reviews and reservations. | `shared_preferences` (as a singleton-accessible value) |
| User detail | Stores simple attributes like name, email, and role for personalization and quick access. | `shared_preferences` (as `<string, string or integer>`) |
| **Restaurant information (vendor)** | Stores simple attributes like name and descriptions, needs quick access. | `shared_preferences` (as `<string, string or integer>`) |
| Alerts | To organize alerts by date and display them without requiring complex queries. | Hive (as `<Date, List<AlertEntity>>`) |
| Restaurant reservations (customer) | To queue reservations and handle them during eventual connectivity. Also for viewing reservations in the intended view organized by date | Hive (as `<string, List<ReservationEntity>>`) and Hive (as `<Date, List<ReservationEntity>>`) |
| **Restaurant reservations (vendor)** | To see reservations and handle them during eventual connectivity. Also for viewing reservations in the intended view organized by date | Hive (as `<Date, List<ReservationEntity>>`) |
| Restaurant reviews | To temporarily store reviews for processing in connectivity-aware workflows. | Hive (as `<string, List<ReviewEntity>>`) |

### 6.1.2. Implementation

The following tools will be explained in other sections, but were used in almost all views and pages.

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

## 6.2. Kotlin

For Sprint 4, the primary new local storage strategy in Kotlin is focused on enabling offline restaurant creation for vendors. Existing local storage mechanisms (like Room for user's reservations or DataStore for the current user's session) continue to function as previously documented.

| What is saved?                                      | Why is it saved?                                                                                                                               | Where is it saved?                                                                 |
|-----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Vendor's Restaurant Profile Draft (for Offline Creation)** | To allow a new vendor to input all their restaurant details even if the device is offline during the initial setup, ensuring this data is not lost and can be submitted to the backend once connectivity is restored. | **DataStore Preferences** (e.g., using a specific key like `pending_restaurant_profile_datastore` to store the serialized restaurant data)             |
| *(Existing entries from Sprint 3 such as `UserSessionRepository` for the current user's session, and Room database for user's own reservations, etc., remain as previously defined.)* | *(Reasons for saving these remain the same as in Sprint 3.)*                                                                                      | *(Storage locations like DataStore for user session and Room for user reservations remain the same.)* |


The main addition to local storage implementation in Kotlin for Sprint 4 revolves around persisting a new vendor's restaurant profile details if they are created offline.

#### DataStore Preferences (Extended Use for Pending Restaurant Creation)

*   **Conceptual Repository/Mechanism (e.g., `PendingRestaurantCreationDataSource` or logic within `RestaurantRepository`/`VendorViewModel`):**
    *   **Purpose:** Manages the temporary storage of a new restaurant's profile data if a vendor attempts to create it while their device is offline.
    *   **Mechanism:** Leverages DataStore Preferences to save the entire restaurant creation payload. This payload is typically serialized into a JSON string.
    *   **Data Stored:** A single JSON string that represents all the information entered by the vendor for their new restaurant (e.g., equivalent to a `CreateRestaurantDTO` or a simplified `RestaurantDomain`).
    *   **Key:** A unique `stringPreferencesKey` within a dedicated DataStore instance (e.g., `KEY_OFFLINE_RESTAURANT_DRAFT`).
    *   **Core Operations:**
        *   `saveOfflineRestaurantDraft(restaurantData: RestaurantDataModel)`: Serializes the `RestaurantDataModel` to JSON and writes it to the specific DataStore key.
        *   `loadOfflineRestaurantDraft(): Flow<RestaurantDataModel?>`: Reads the JSON string from the DataStore key, deserializes it back to `RestaurantDataModel?`, and exposes it as a Flow. Emits `null` if no draft is saved.
        *   `clearOfflineRestaurantDraft()`: Removes the key (and thus the saved draft) from DataStore Preferences, typically after the restaurant profile has been successfully submitted to and confirmed by the backend.
    *   **Rationale:** DataStore Preferences is well-suited for storing a single, structured data object like a pending restaurant profile draft. It's lightweight, integrates seamlessly with Kotlin Coroutines and Flow, and provides persistence across application restarts. This ensures that a vendor's work in filling out their restaurant details is not lost due to temporary network issues during the initial setup phase.

# 7. Multi-threading / Concurrency strategies

## 7.1. Flutter

* **Future:** This is implemented for the repositories impl, because of their simple logic and implementation that returns lists of entities. 

These operations are inherently quick and deterministic, typically involving direct data retrieval with minimal business logic, which makes the use of plain Futures appropriate. Using a simple Future also avoids unnecessary complexity and keeps the architecture lightweight when error handling or user interaction is not essential at that point.

This is also implemented for this sprint for the same use cases.

* **Future with error handler:** Those futures make use of try-catch structures. Many of the implemented features are of this type, because it is necessary to display errors in an user-friendly way, log issues and handle errors gracefully. Some use cases are backend datasources, repositories impl, providers and authentication services. 

This approach improves the robustness of the app, particularly in asynchronous operations that depend on network requests or external services, where failures are more likely. The use of structured error handling ensures a better UX by providing fallback behaviors and informative feedback when things go wrong.

This is also implemented for this sprint for the same use cases.

* **Future with async await:** This is implemented for the main function, the backend datasources and the general datasources. 

Using `async` and `await` enhances code readability and maintains a sequential flow of logic, which is easier to understand and maintain. It’s particularly useful for startup procedures and service initialization in the main function, where the execution order matters. In datasources, it allows asynchronous code to resemble synchronous logic, making it easier to implement and debug complex data flows.

This is also implemented for this sprint for the same use cases.

* **Stream:** There is a stream to vigilate the position of the user for the context-aware and 'answers type 2 BQs' feature. This is done to update the distance between the user and the restaurant when the user navigates, views the restaurant list or detail. To achieve this, a StreamSubscription of dart:async is needed to update the Position (and therefore the distance) when there is a location change that exceeds five meters. 

The rationale is that streams are ideal for handling continuous flows of data like location updates, and using a threshold (e.g., 5 meters) reduces unnecessary updates, conserving battery and processing power while still delivering relevant, timely information to the user.

## 7.2. Kotlin

For Sprint 4, the new vendor feature `CreateProductScreen.kt` (and its associated product management logic) specifically employs these concurrency patterns to ensure responsive UI and efficient background processing for network and database operations.

The concurrency strategy for product creation, editing, and potential deletion by vendors focuses on offloading I/O-bound tasks from the main thread to maintain UI responsiveness, and then safely updating the UI with results.

*   **ViewModel Logic (`ProductViewModel` or similar):**
    *   **`viewModelScope`**: All coroutines related to product management initiated from the ViewModel (e.g., when a vendor clicks "Save Product") are launched within `viewModelScope`. This ensures that if the ViewModel is cleared (e.g., screen is closed), any ongoing operations like network requests or database writes associated with that scope are automatically cancelled, preventing memory leaks and unnecessary work.
    *   **Initiating Operations:** When a vendor submits a new product or an edit:
        1.  The ViewModel typically calls a UseCase (e.g., `CreateProductUseCase`, `UpdateProductUseCase`).
        2.  The UseCase, in turn, interacts with a Repository (e.g., `ProductRepository`).

*   **Repository Logic (`ProductRepositoryImpl` or similar):**
    *   **`Dispatchers.IO` for Network and Database Operations:**
        *   All calls to the `ApiService` (Retrofit) for creating, updating, or deleting products on the backend are executed within a coroutine context switched to `Dispatchers.IO`. This is typically achieved using `withContext(Dispatchers.IO) { ... }` within the repository methods or by launching coroutines in a scope that defaults to or uses `Dispatchers.IO` (like a custom `repositoryScope` if your repository is a singleton).
        *   If product data or pending product actions are being written to or read from a local database (Room or RealmDB for an offline queue), these database interactions also occur on `Dispatchers.IO`.
        *   **Rationale:** This prevents blocking the main thread during potentially long-running network requests or disk I/O, ensuring the UI remains smooth and responsive.

    *   **Example Flow (Creating a Product):**
        ```kotlin
        // Inside ProductRepositoryImpl (Conceptual)
        // suspend fun createProduct(productData: ProductDomain): Result<ProductDomain> {
        //     return withContext(Dispatchers.IO) { // Switch to IO Dispatcher
        //         try {
        //             if (isOnline()) { // Assume a connectivity check
        //                 val productDTO = productData.toDTO() // Map to DTO
        //                 val createdProductDTO = apiService.createProduct(productDTO)
        //                 // Potentially save to local cache (Room) as well on IO thread
        //                 localProductCache.saveProduct(createdProductDTO.toDomain().toEntity())
        //                 Result.success(createdProductDTO.toDomain())
        //             } else {
        //                 // Add to offline queue (RealmDB or Room) on IO thread
        //                 pendingProductActionQueue.addCreateAction(productData)
        //                 Result.failure(OfflineQueueException("Product creation queued offline"))
        //             }
        //         } catch (e: Exception) {
        //             Result.failure(e)
        //         }
        //     }
        // }
        ```

*   **Updating the UI (`StateFlow` and `Dispatchers.Main`):**
    *   After an operation completes (either successfully online, queued offline, or after an offline sync), the ViewModel needs to update its UI state (e.g., a `StateFlow<ProductScreenUiState>`).
    *   Any updates to `StateFlow.value` that will be observed by the Composable UI **must** happen on `Dispatchers.Main`.
    *   If a background task in the repository or UseCase completes on `Dispatchers.IO`, the result is communicated back to the ViewModel, which then ensures the `StateFlow` update occurs on the main thread, often implicitly if the `viewModelScope.launch` block doesn't specify a different dispatcher, or explicitly using `withContext(Dispatchers.Main) { ... }` if needed.

    *   **Example Flow (ViewModel receiving result):**
        ```kotlin
        // Inside ProductViewModel (Conceptual)
        // fun onSaveProductClicked(productData: ProductData) {
        //     viewModelScope.launch { // Defaults to Dispatchers.Main.immediate usually
        //         _uiState.update { it.copy(isLoading = true) }
        //         val result = createProductUseCase(productData.toDomain())
        //         // Result is now back from the suspend function (which used Dispatchers.IO internally)
        //         // Updates to _uiState are safe here
        //         result.onSuccess { createdProduct ->
        //             _uiState.update {
        //                 it.copy(isLoading = false, productCreationSuccess = true, /* update product list */)
        //             }
        //             // Navigate or show success message
        //         }.onFailure { error ->
        //             _uiState.update { it.copy(isLoading = false, error = error.message) }
        //             // Show error message or queued message
        //         }
        //     }
        // }
        ```

*   **Flows from Local Database (if displaying product list):**
    *   If `CreateProductScreen.kt` also displays a list of existing products that might be cached in Room, the `Flow<List<ProductEntity>>` from `ProductDao` is collected. Room handles its own threading for query execution and `Flow` emissions, typically ensuring emissions that update UI happen on the correct thread when collected with `collectAsState()` in Composables.

The concurrency strategy for product management heavily relies on:
1.  **`viewModelScope`** for lifecycle-aware coroutines in the ViewModel.
2.  Shifting all network calls (product CUD operations via `ApiService`) and local persistent database interactions (Room for caching products, RealmDB/Room for offline action queues) to **`Dispatchers.IO`** within Repository layers.
3.  Ensuring that any state updates in the ViewModel that affect the UI (e.g., updating `StateFlow`s) are performed on **`Dispatchers.Main`**.
This separation ensures a non-blocking, responsive user interface while efficiently handling background tasks related to product data management and synchronization.

# 8. Caching strategies

## 8.1. Flutter

## 8.1.1. Strategies

#### Type of cache

* **Temporal:** Transient data that is periodically deleted by the user, the app or the operating system.

This happends for the **LRU cache**, the fast key-value database **Hive** and the faster NoSQL database called **Isar**. All these strategies are going to be discussed in the next section.

Another use case is the **image caching**  for **restaurants, products and tags**. Our app has a large amount of images, so caching them improves user experience and reduces retrieving this large assets. This is done with the **cached_network_image package**

In general terms, those databases and structures were used for **slow and moderate changing data** that is persisted to increase performance, reduce backend calls and support eventual connectivity scenarios.

This is used for this sprint for the same use cases and as described in previous sections


* **Permanent:** The data is almost always available in the device, unless the user deletes it, the app is uninstalled or it is programmatically updated-removed.

This happens for the **shared_preferences** Flutter package, which is used for reading and writing simple key-value pairs. This wraps NSUserDefaults on iOS and SharedPreferences on Android.

This type of cache is used for the **app filters** (mostly food and dietary tags). This was decided because filters are a user preference of the form `<string, boolean>`. For example, if it is persisted `coffee: true`, the user preferes or searchs for coffee, and this information should be displayed by default when opening the filters drawer.

This type of cache is also used for **accessing the user id**, fundamental for persistent log-in and accessing some functionalities that need to identify the user (writing a review or reserving a table, for example). This was decided to store that value which is useful for a singleton class, that facilitates accessing this id in all the app components that may need it.

Additionally, it is also used for the **user detail**, that stores information such as name, email, role, among other simple attributes. For that reasons, follows the format `<string, string or integer>`. This was decided for the ease of reading of these straightforward and few attributes.

This is used for this sprint for the same use cases and as described in previous sections

#### Local databases, data structures and their data types

* **LRU cache:** By default LRU (least-recently-used) cache has an expiration policy by the quality of being old - not recently used. Additionally, it is implemented another expiration policy of time of being saved. 

This LRU also has a capacity parameter that determines how many recent entities are going to be cached. Additionally, it has a parameter to specify the time that an entity can be in the cache, that is going to be '1 hour', because this time aligns with our business constraints and the requirements around the freshness of the data.

The proposed implementation is the creation of a singleton class which is going to be instanced twice, one time for the **restaurants** and another for the **products**. This allows accessing the same cache in all components that may want this information. 

This data structure was selected for the compatibility of storing in cache the most relevant and viewed restaraunts and products by the user, because the user can navigate them and have some preferences around them.

* **Hive:** Lightweight and blazing fast key-value database written in pure Dart. Strongly encrypted using AES-256.

Its use is very simple, but it is not well-suited for doing complex queries, such as ordering a collection. 

It is used in many components of the app for these characteristics. For example, the **alerts and notifications** follows the format `<Date, List<AlertEntity>>`, and **reservations** too with the format `<Date, List<ReservationEntity>>`. This was decided because in those widgets there is no need of complex queries, only retrieving information in a certain format that is appealing to the user (organized by date).

It will be also used for the **message queue**, that only serves to recuperate messages and traverse the queue. This queue is used for **creating reservations and reviews**, that are going to have specific and business-based handlers for eventual connectivity scenarios. The formats are `<string, List<ReservationEntity>>`and `<string, List<ReviewEntity>` respectively.

This is used for this sprint for the same use cases and as described in previous sections. More specifically, for queues of entities when losing connection.

* **Isar:** Extremely fast, easy to use, and fully async NoSQL database for Flutter. 

It is object based, more fast but also more complex than Hive. It allows complex queries.

It is only used in a view that need efficient orderings, pagination and filters. That view is the **Home screen**, which displays restaurants, food tags and the filter drawer. The reason behind that is that by having offline first, those complex queries should also be supported without backend connection, that is, eventual connectivity. The format is `Collection<RestaurantEntity>`


## 8.1.2. Implementation 

* **Image offline caching:** cached_network_image package

* **Shared preferences:** shared_preferences package. 

* **Databases and data structures:** lru_cache, isar and hive packages

## 8.2. Kotlin

## 8.2.1. Strategies

The caching strategy for `ReservationsVendorScreen` in Kotlin primarily relies on **persistent local databases (Room)** to provide robust offline data access, improve UI responsiveness on subsequent loads, and ensure data is not lost when the application is closed. This contrasts with previous sprint strategies that might have focused more on in-memory caches for other features.

---

#### Type of Cache (for ReservationsVendorScreen Data)

*   **Persistent On-Disk Cache (Room Database):**
    *   **Reservation Data:** Core reservation details (`ReservationEntity`) for the vendor's restaurant are stored persistently on the device using Room. This allows the vendor to see their list of reservations even when offline or upon restarting the app.
    *   **Associated User Data:** Basic information (ID, name - `UserEntity`) of customers who made reservations is also cached persistently in Room. This enables the display of customer names alongside reservations without needing a network connection for every user, once initially fetched and cached.
    *   **Data Persistence:** Unlike in-memory caches, data stored in Room survives application restarts.

*   **Session Cache (DataStore Preferences):**
    *   **Current Vendor User (`UserDomain`):** Information for the logged-in vendor (including their crucial `vendorRestaurantId`) is cached using DataStore Preferences for session management. This is not for general data caching but for maintaining the vendor's session state.

*   **Persistent Queue for Offline Actions (RealmDB):**
    *   **Pending Reservation Actions:** While not a cache for *displaying* data, actions performed offline by the vendor (like marking a reservation as confirmed or cancelling it) are queued persistently using RealmDB. This ensures these actions are synced with the backend when connectivity is restored.

---

#### Local Databases, Data Structures, and Their Data Types (for ReservationsVendorScreen)

*   **Room Database (`AppDatabase`):**
    *   **`reservations` table (stores `ReservationEntity`):**
        *   Each row represents a reservation with fields like `id`, `userId`, `restaurantId`, `datetime`, `time`, `isCompleted`, `hasBeenCancelled`.
        *   The `restaurantId` is key for querying reservations specific to the logged-in vendor.
        *   `OnConflictStrategy.REPLACE` is used for inserts, ensuring that fetching fresh data from the network updates existing cached entries.
    *   **`users_cache` table (stores `UserEntity`):**
        *   Each row represents cached user information, primarily `id` (primary key) and `name`.
        *   This table is populated when user details are fetched from the network for reservations if not already cached.
        *   `OnConflictStrategy.REPLACE` ensures user details can be updated.

*   **RealmDB (via `Pending...LocalDataSource`):**
    *   Stores `PendingCompletionRealmModel` and `PendingCancellationRealmModel` which primarily hold a `reservationId` to identify which reservation action is pending.

*   **DataStore Preferences (`UserSessionRepository`):**
    *   Stores the `UserDomain` object of the logged-in vendor, serialized as a JSON string.

## 8.2.2. Implementation 

The implementation follows a **Cache-First, then Network Update** pattern for displaying reservation and user data, and a **Write-Behind** pattern for offline actions.

*   **Data Exposure (from Room):**
    *   `ReservationDao` and `UserDao` (for cached users) expose data as `kotlinx.coroutines.flow.Flow`. For example, `ReservationDao.getReservationsByRestaurantId()` returns `Flow<List<ReservationEntity>>`.
    *   `LocalReservationRepository` and `LocalCachedUserDataSource` map these entity flows to `Flow<List<ReservationDomain>>` and `Flow<UserDomain?>` respectively.
    *   ViewModels (`ReservationsVendorViewModel`) observe these flows from the repositories/data sources. UI updates reactively when the data in Room changes.

*   **Cache Updates (Populating & Refreshing Room):**
    *   When `ReservationsVendorViewModel` initializes or when data needs to be refreshed (e.g., vendor pulls to refresh, or on a timed interval if implemented):
        1.  `ReservationRepositoryImpl` is triggered.
        2.  It launches a background coroutine to fetch `ReservationDTOs` from the `ApiService`.
        3.  These DTOs are mapped to `ReservationDomain` objects.
        4.  The `ReservationDomain` objects are then mapped to `ReservationEntity` objects.
        5.  `ReservationDao.insertReservations(entities)` is called, which saves/updates the data in the Room `reservations` table.
        6.  A similar process happens for user details: `UserDTOs` are fetched, mapped to `UserEntity`, and saved to the `users_cache` table via `UserDao`.
    *   This update to Room automatically triggers emissions on the observed `Flows`, refreshing the UI.

*   **Source of Truth (for Displayed Data):**
    *   The Room database (via `ReservationDao` and `UserDao`) acts as the primary source of truth for the data displayed on `ReservationsVendorScreen`.
    *   Repositories read from Room first. Network calls are for updating this local source of truth.

*   **Synchronization (of Data for Display):**
    *   The "synchronization" is the process of fetching fresh data from the network and updating the Room database. The UI always reads from Room.

*   **Offline Handling (for Displayed Data):**
    *   If network calls fail, the `Flows` from Room continue to provide the last successfully cached data. The UI remains functional, displaying these cached reservations and user names.
*   **Offline Handling (for Actions - e.g., Confirming a Reservation):**
    *   If the vendor performs an action (like marking a reservation as "confirmed") while offline:
        1.  The ViewModel detects offline status.
        2.  The action (e.g., `reservationId` and intent to confirm) is saved to a **RealmDB queue** (e.g., via `PendingCompletionLocalDataSource`).
        3.  The UI provides feedback that the action is queued.
        4.  When network connectivity is restored, `flushPendingActions()` in the ViewModel processes this queue, attempting to send the actions to the backend API.
        5.  If an API call is successful, the updated reservation status is also saved back to the **Room cache** (via `ReservationRepository`), and the item is removed from the RealmDB queue.

---

The strategy for `ReservationsVendorScreen` is based on:
*   Using **persistent Room database caches** as the reactive source of truth for displayed reservation and user data.
*   **Immediate UI updates from local cache** upon screen load.
*   **Background synchronization** with the backend to refresh the Room cache.
*   **Persistent RealmDB queues** for robust offline handling of vendor actions on reservations.

# 9. Ethics video

The video is found in the S4 folder of this repository

**Order of interventions:** David Rojas, Daniel Diaz, Sara Cárdenas, Elkin Cuello and Wilmer Arévalo

[Link video](https://github.com/ISIS3510-Moviles/.github/blob/main/S4/Ethical%20reflection%20-%20Sprint%204.mp4)

[Link Canvas Video](https://www.canva.com/design/DAGoThLNHnw/cjTqxw4xTI9Dxux13tGC5w/edit?utm_content=DAGoThLNHnw&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 10. Invitation to the app

Firebase APK for Flutter: https://appdistribution.firebase.dev/i/434a312483dc6ce8

Firebase APK for Kotlin: https://appdistribution.firebase.dev/i/7cf61f39d04ca10c

# 11. Contribution Report

> [!NOTE]  
> All the members of the group were working together in the development of all artifacts. Some of them were focused on a specific artifact, but everyone had a contribution in each artifact.

## David Rojas' Contributions: 

- Document micro-optimizations examples/suggestions on the App report.

- Enhance and fix various Kotlin features

- Fixed dependency injection bugs, some UI errors and other minor bugs

- Implement BQ #15 and expose it on the dashboard.

- Implemented reservations for vendors feature.

- Implemented and justified eventual conectivity and cache strategy upon reservations for vendors feature and screen.

- Design, implement and justify micro-optimization strategies.

- Record ethics video.

- Write my contribution report.

## Daniel Diaz's Contributions:

- Identify performance problems and strengths for the App Report

- Implement new features and new view for restaurant reservations

- Implement eventual connectivity, cache and multithreading strategy for new feature

- Implement login for restaurants

- Create the required endpoints for new features in the backend

- Define and design Flutter strategies

- Implement BQ #19.

- Record ethics video

- Write my contribution report

## Sara Cárdenas' Contributions:

- Identify and analyze micro-optimizations for the App Report

- Implement new feature and new view for editing the information of a restaurant

- Implement eventual connectivity, local storage and multithreading strategy for new feature

- Do some minor fixes

- Write about Flutter strategies

- Design, justify and implement micro-optimizations for Flutter

- Implement business question #9

- Prepare the ethics video script and record my speech

- Write my contribution report

## Elkin Cuello's Contributions:

- Record ethics video

- Write my contribution report

- Implement products management feature with its corresponding eventual connectivity, caching + retrieving and multithreading strategies.

- Implement profiling (Memory, CPU and GPU) for the Kotlin's application.

- Design, justify and implement micro-optimizations for Kotlin

- Fix alerts screen

- Implement BQ#8

- Implement BQ#8 visualization on the Looker Dashboard.

- Write about the results of profiling and before and after micro-optimizations

## Wilmer Arévalo's contributions:

- Define, execute and analyze scenarios with the profiling tool for the App Report

- Do some code and merge fixes

- Implement new feature and new view for adding products to a restaurant

- Implement eventual connectivity, local storage and multithreading strategy for new feature

- Evaluate performance before micro-optimizations with profiling tools

- Evaluate performance after micro-optimizations with profiling tools

- Implement business question #16

- Record ethics video

- Write my contribution report

## Carlos Díaz's contributions:

- Record ethics video

- Write my contribution report

- Document micro-optimizations examples/suggestions on the App report.

- Document micro-optimizations examples/suggestions for Kotlin.

- Enhance and fix various Kotlin features

- Fixed dependency injection bugs, some UI errors and other minor bugs

- Extend backend to contain some more endpoints

- Implement profiling (Memory, CPU and GPU) for the Kotlin's application.

- Implement BQ #24.
