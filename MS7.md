# 1. Complementing Value Proposition (Smart Features/CAS features)

### Smart Features

| Feature                     | Description                                                                                                                               | Value Generated                                                                                    |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Personalized Recommendations | Uses machine learning to analyze user preferences and past behavior to suggest tailored options. Example: "Based on your history, try the new vegan taco stand near the library!" | Reduces decision fatigue, increases discovery of relevant vendors, and boosts user retention.   |
| Predictive Wait Times        | Leverages historical foot traffic data and real-time check-ins to estimate wait times. Example: "Café Green: 8-min wait (usually 15 mins at this time)." | Saves time, improves schedule adherence for busy users, and balances vendor traffic.           |
| Dynamic Dietary Alerts       | Automatically flags allergen risks in user-uploaded menus using NLP. Example: "Warning: This dish contains nuts (mentioned in 3 reviews)." | Enhances safety for users with dietary restrictions and builds trust in crowdsourced data.     |

### Context-Aware System Features

| Feature               | Description                                                                                                           | Value Generated                                                          |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Adaptive Navigation   | Uses GPS, ambient light sensors, and Wi-Fi signals to switch between GPS maps (outdoor) and text directions (indoor/low signal). Example: "Switch to text guidance?" | Ensures reliability in diverse environments, reducing frustration and misdirection. |
| Contextual Notifications | Triggers alerts based on time, location, and user habits. Example: "The smoothie cart you love is 100m away and closes in 20 mins!" | Drives spontaneous visits, supports vendors, and reduces FOMO. |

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

#### Actuators
- Push notifications  
- AR overlays  
- Dynamic UI adjustments  

### Differentiation From Competitors

| Competitor   | Limitation |
|-------------|------------|
| Google Maps | No campus-specific context adaptation (e.g., indoor text guidance). |
| Yelp        | Static data; lacks real-time, sensor-driven updates. |
| Instagram   | Passive discovery vs. proactive, context-aware recommendations. |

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

The stardard was more or equal to 4.5:1 for accessibility.

**Appropiate for text and background**

White smoke - Oxford blue: 14.91:1

Orange web - Oxford blue: 8.25:1

Orange Pantone - Oxford blue: 5.17:1

Dark spring green - White smoke: 4.87:1

Crimson - White smoke: 4.58:1

**Not appropiate for text and background**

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

## 2.3. Icons

## 2.4. Images and illustrations

## 2.5. UI prototype

[Link prototype](https://www.figma.com/design/CCEovG9sfTX0uWewEOfsPA/ISIS3510-Gastronomic-Offer?node-id=219-1050&t=m9LG1zVqNEN2Gm93-1)

## 2.6. Navigational patterns


# 3. Other deliverables

## 3.1. Architectural design

### Components diagram



### Deployment diagram



### Class diagram



### Rationale behind the decisions




## 3.2. Architectural pattern for each platform

### Flutter
