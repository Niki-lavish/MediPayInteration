# Project Blueprint

## Overview

This project is a modern, single-page corporate website for "Harmonation Inc." (和訊股份有限公司). It features a clean, professional design with a dark theme, utilizing a blue and gold color palette. The application is built with Vue.js, Vite, and TypeScript, following modern front-end best practices. The user interface is designed to be responsive and visually appealing, with sections for a hero banner, services, about us, and a contact form.

## Implemented Features & Design

This section documents all the styles, designs, and features implemented in the application from the initial version to the current version.

### **Global Styles & Layout**

*   **Framework:** Vue.js with Vite and TypeScript.
*   **Primary Font:** `Inter`, with a fallback to `sans-serif`.
*   **Body Background:** Dark blue (`#0A192F`).
*   **Text Color:** Light grey (`#cdd8e4`) for general text.
*   **Layout:** The main `App.vue` uses a standard layout with a Header, a main content area (`<router-view>`), and a Footer.

### **1. Header Component (`src/components/Header.vue`)**

*   **Functionality:**
    *   Displays the company logo and name "Harmonation".
    *   Contains a navigation bar with links: "首頁", "我們的服務", "關於我們", "聯絡我們".
    *   Includes a "Get a Quote" button.
*   **Styling:**
    *   **Background:** Transparent.
    *   **Position:** Fixed at the top of the page (`position: fixed`) with a high `z-index` to stay above other content.
    *   **Layout:** Uses Flexbox to space out the logo, navigation links, and the button.
    *   **Logo:** Styled with a gold color (`#FFD700`).
    *   **Navigation Links:** Light blue text (`#A0B4C8`) with a hover effect that turns them white.
    *   **"Get a Quote" Button:** Gold background (`#FFD700`) with dark text, and a hover effect that darkens the gold.
    *   **Responsiveness:** On smaller screens, the navigation links are hidden, preparing for a future mobile menu.

### **2. Hero Section (Home View - `src/views/Home.vue`)**

*   **Functionality:**
    *   Displays a prominent headline: "Harmonizing Your Digital World".
    *   Includes a sub-headline and a brief introductory paragraph.
    *   Features a primary Call-to-Action (CTA) button "探索我們的解決方案" and a secondary button "與我們聯絡".
*   **Styling:**
    *   **Layout:** Centered content, with significant padding to create a spacious feel.
    *   **Typography:**
        *   The main headline is large and bold.
        *   Sub-headline and paragraph have distinct styling for hierarchy.
    *   **Buttons:**
        *   Primary button has a vibrant blue background.
        *   Secondary button has a more subtle, outlined style.
    *   **Animation:** A subtle particle animation (`vue-particles`) runs in the background to add a dynamic, techy feel. The particles are configured to be small, numerous, and interactive on hover.

### **3. Services Section (`src/components/Services.vue`)**

*   **Functionality:**
    *   Displays a grid of services offered by the company.
    *   Each service is presented in a "card" with an icon, a title (e.g., "網頁設計與開發"), and a short description.
*   **Styling:**
    *   **Layout:** A responsive grid that adjusts the number of columns based on screen size.
    *   **Cards:**
        *   **Background:** A slightly lighter shade of the background blue (`#172a45`) with a subtle border.
        *   **Hover Effect:** Cards have a "lift" effect on hover, with a growing border and a background color change.
        *   **Icons:** Provided by an icon library, styled in the gold accent color.
        *   **Typography:** Clear titles and descriptive text.
    *   **Section Title:** A clear, centered title "我們的服務" to introduce the section.

### **4. About Us Section (`src/components/AboutUs.vue`)**

*   **Functionality:**
    *   Provides information about the company's mission, vision, and values.
    *   Features a section with an image on one side and text on the other.
*   **Styling:**
    *   **Layout:** A two-column layout on larger screens, which stacks vertically on mobile.
    *   **Image:** A placeholder image is used, representing the company's team or office.
    *   **Text:** Well-structured text with clear headings for "我們的使命" (Our Mission) and "我們的願景" (Our Vision).

### **5. Contact Us Section (`src/components/ContactUs.vue`)**

*   **Functionality:**
    *   A comprehensive contact form for users to send inquiries.
    *   Fields include: Name, Company Name, Phone, Email, Message.
    *   Includes a checkbox group for "How did you hear about us?".
    *   Requires acceptance of a privacy policy.
*   **Styling:**
    *   **Background:** A striking background image (`contact-us-bg.jpg`) with a dark, semi-transparent gradient overlay to ensure text readability. The gradient is stronger on the left side where the form is.
    *   **Form Container:**
        *   Positioned to the left side of the section.
        *   Has a translucent, blurred background (`backdrop-filter: blur(10px)`).
        *   **Padding:** `3rem` on all sides for uniform internal spacing.
    *   **Form Fields:**
        *   **Layout:** All labels and input fields are left-aligned.
        *   **Width:** Input fields and the submit button have a `width: 100%` and `box-sizing: border-box` to ensure they are perfectly aligned and have the same width.
        *   **Styling:** White background, dark text, and a blue focus highlight.
    *   **Submit Button:** Blue background (`#007bff`) that darkens on hover.

### **6. Footer Component (`src/components/Footer.vue`)**

*   **Functionality:**
    *   Displays copyright information and contact phone number.
*   **Styling:**
    *   **Background:** A horizontal linear gradient from dark blue (`#0A192F`) to a slightly lighter blue (`#172a45`), matching the site's overall theme.
    *   **Text:** Light blue text (`#A0B4C8`).
    *   **Layout:** Centered text with `1.9rem` of vertical padding.

## Current Task: Create Project Blueprint

This section outlines the plan for the *current* requested change.

1.  **Confirm UI Adjustments:** Finalize all UI tweaks for the "Contact Us" form and the "Footer" with the user.
2.  **Generate Blueprint File:** Create the `blueprint.md` file in the project's root directory.
3.  **Document Project State:** Populate the blueprint with a comprehensive overview of the project and a detailed breakdown of all implemented components, features, and styling decisions.
4.  **Inform User:** Notify the user about the creation and purpose of the `blueprint.md` file, establishing it as a single source of truth for the project's current state.
