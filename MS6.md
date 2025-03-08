> [!WARNING]  
> There were considerable changes, so these design decisions were updated in the MS7.
> **DO NOT USE THIS SECTION FOR IMPLEMENTATION REFERENCE**

# 1. Value proposition

CampusBites transforms the way students and staff navigate campus dining by centralizing food discovery into a single, user-driven platform. By leveraging real-time updates, crowdsourced reviews, and text-based location descriptions, the app eliminates the frustration of outdated or incomplete information, making it easier to find meals that match dietary needs, budgets, and schedules. Unlike conventional food discovery platforms, CampusBites prioritizes hidden vendors and equitable visibility, ensuring that small businesses receive the same exposure as well-known eateries. With features like allergen filters, wait-time estimates, and offline accessibility, the platform enhances efficiency, inclusivity, and transparency, ultimately creating a seamless and informed dining experience for the entire university community.

There are several **differences with existing solutions**. Google Maps lacks campus specific filters and locations. Yelp has no directions for hidden spots, and no information about hidden gems. Instagram relies on hashtags, and does not have structured data for the user. Therefore, the app differentiates with hybrid navigation, equity focused tagging and focus on the university niche.

# 2. UI/UX design

## 2.1. Color palette and its rationale

**Approximate name of the colors:** Orange Pantone (#f46417), Orange web (#f9a825), Dark spring green (#277a46), White smoke (#f5f5f5), Oxford blue (#11203a)

![image](https://github.com/user-attachments/assets/de1caafb-f8b1-4a87-9d4a-4272cdf77c61)

### Rationale

**Orange Pantone:** For the primary color. It is a strong orange. This vibrant hue evokes energy, enthusiasm and warmth, making it ideal for capturing attention and creating a sense of excitement around food discovery. It also aligns with the app’s mission to foster community engagement and inclusivity, as orange is often associated with friendliness and approachability.

**Orange web:** For the secondary color. It is an amber yellow or a light orange. This softer, warmer shade complements the primary orange while maintaining a cohesive color palette. It adds a touch of playfulness and creativity, reflecting the app’s user-driven, dynamic nature. Its lighter tone also ensures visual hierarchy, allowing the primary color to stand out while still being harmonious.

**Dark spring green:** For the accent color. It is a vivid dark green. This color introduces a refreshing and natural contrast to the warm oranges, symbolizing sustainability, healthy food choices, money and growth. It aligns with the app’s emphasis on dietary preferences, ingredient transparency and vendors support. The green also adds a calming balance to the energetic orange palette, creating a visually appealing and well-rounded design.

**White smoke:** For the background. It is a light gray similar enough to white. This neutral tone provides a clean and modern foundation, ensuring that the vibrant primary and secondary colors pop without overwhelming the user. It enhances readability and creates a sense of spaciousness, making the interface feel intuitive and user-friendly.

**Oxford blue:** For the main texts and paragraphs. It is an elegant dark blue similar enough to black. This sophisticated color offers high contrast against the light background, ensuring readability and accessibility. Its deep professional tone conveys trust and reliability, reinforcing the app’s commitment to accuracy and transparency in information. The blue also adds a subtle contrast to the warm palette, creating a balanced and polished aesthetic.

### Contrast checks:

**Appropiate for text and background**

White smoke - Oxford blue: 14.91:1

Orange web - Oxford blue: 8.25:1

Orange Pantone - Oxford blue: 5.17:1

Dark spring green - White smoke: 4.87:1

**Not appropiate for text and background**

Dark spring green - Oxford blue: 3.06:1

Orange Pantone - White smoke: 2.88:1

Orange web - Dark spring green: 2.69:1

Orange web - White smoke: 1.81:1

Orange Pantone - Dark spring green: 1.69:1

Orange Pantone - Orange web: 1.59:1

## 2.2. Fonts

**[Inter](https://fonts.google.com/specimen/Inter/about?query=inter):** For display and titles. It is a variable font family carefully crafted & designed for screens. Inter features a tall x-height to aid in readability of mixed-case and lower-case text. Several OpenType features are provided as well, like contextual alternates that adjusts punctuation depending on the shape of surrounding glyphs, slashed zero for when you need to disambiguate "0" from "o", tabular numbers, among others.

**[DM Sans](https://fonts.google.com/specimen/DM+Sans/about):** For paragraphs. It is a low-contrast geometric sans serif design, intended for use at smaller text sizes. DM Sans supports a Latin Extended glyph set, enabling typesetting for English and other Western European languages.

**Example:**

![image](https://github.com/user-attachments/assets/0bc610b8-1b15-4de7-8173-393adddc0b3c)

![image](https://github.com/user-attachments/assets/9c4dd4f6-b838-47d9-a0e7-e2efe0e3c5de)

## 2.3. Icons and image

The proposed **logotype** is the following. It displays the name of the app, as well as a 'fast Mexican taco'. It represents food, the variety of the campus gastronomical offer and the dynamism that we want to offer to our users.

![image](https://github.com/user-attachments/assets/0ab65934-0030-4314-95cc-1e835dec8e04)

The **icons** are from Material Design 3. They were selected for their relationship with Android, their consistency and belonging to a well-known standard. The selected icons are not full, they have an empty fill.

![image](https://github.com/user-attachments/assets/024ffbc0-3ec3-4e7a-a87c-2bd269d98e76)

The **images** are realistic, because we are going to show real dishes offered by the restaurants. However, we are also going to display the restaurants logotypes, and they are usually animated in 2D

![image](https://github.com/user-attachments/assets/22539a74-2309-4217-a3dd-85330ca6bb1d)

![image](https://github.com/user-attachments/assets/8f5113ca-13b7-4fe2-90fd-ed7bf20b5d4c)

## 2.4. UI prototype

[Link prototype](https://www.figma.com/design/CCEovG9sfTX0uWewEOfsPA/ISIS3510-Gastronomic-Offer?node-id=219-1050&t=m9LG1zVqNEN2Gm93-1)

## 2.5. Navigational patterns

The notifications, home link and pull to refresh navigational patterns are used. As for the content patterns, there is a consistent use of tags, cards, categorization, carousels and continuous scrolling as patterns. Finally, there is a top navbar. 
