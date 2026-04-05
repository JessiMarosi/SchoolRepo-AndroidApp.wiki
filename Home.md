# Android App Project Outline

## Project Description

This project is an Android app that helps users plan meals and track their daily calories in a simple and organized way. This app will be easy to use and consistent, so that users can manage their meals in one place without extra hassle.

## Problem Addressed

Sticking to a diet can be hard when meal planning feels overwhelming or messy. This app makes it easier by letting users quickly enter meals, track calories, and see their daily plan.

## Platform

* Native Android application  
* Developed using Android Studio  

## Functionality

* Add meals for breakfast, lunch, dinner, and snacks  
* Track calories for each meal  
* View daily meal plans  
* View total daily calorie intake  
* Edit or remove meals  

## Design (Wireframes Concept)

The app will have a clean, simple layout that is easy to use. The main screens are:

* Daily view screen showing meals and total calories  
* Meal entry screen for adding new meals  
* Simple navigation with minimal user friction  

## App Structure (Planned)

### Screens

**Main Screen (Daily View)**  
Displays all meals for the day  
Shows total calories  

**Add Meal Screen**  
Input meal type  
Input food name  
Input calorie value  
Save meal  

**Meal List / Management**  
View all meals entered  
Edit or delete meals  

## Data Model (Planned)

Each meal entry will include:

* Meal ID  
* Meal name  
* Meal category (breakfast, lunch, dinner, snack)  
* Calories  
* Date  

## Module 2 Progress Update

In Module 2, the project moved from the idea stage to the first steps of development.

Updates include:

* Confirmed Android Studio as the required development environment  
* Created the initial Android project  
* Refined app structure and functionality  
* Began organizing how screens and features will be implemented  

Because I had limited access to uCertify materials, I relied on the project instructions and my own planning to make progress.

## Future Enhancements (Post-Project)

* Improved UI/UX design  
* Additional tracking features (optional)  
* Potential expansion of functionality  

---

# Meal Planning App – Wireframe Design

## 1. Home Screen (Dashboard)

**Purpose:** Central hub for navigation

**Layout:**

* App title at the top  
* Weekly overview/summary to encourage progress  
* Buttons:  
  * Plan Meals  
  * Create/Edit/View Grocery List  
  * Save/View Recipes  
* Bottom navigation bar:  
  * Home | Planner | Grocery | Recipes | Settings  

**Functionality:**

* Provides quick access to all major features  
* Displays a summary of the current week  

---

## 2. Weekly Meal Planner Screen

**Purpose:** Plan meals for each day

**Layout:**

* List of days (Monday–Sunday)  
* Each day includes:  
  * Breakfast  
  * Lunch  
  * Dinner  
* “+ Add Meal” option for each section  

**Functionality:**

* Users can input or select meals  
* Meals can be reused or selected from saved recipes  
* Data connects to the grocery list automatically  

---

## 3. Recipe Screen

**Purpose:** View and manage recipes

**Layout:**

* Search bar at top  
* Scrollable list of recipes  
* Recipe cards include:  
  * Name  
  * Short description  

**Detailed View:**

* Ingredients list  
* Step-by-step instructions  

**Functionality:**

* Recipes can be selected during meal planning  
* Ingredients feed into grocery list generation  

---

## 4. Grocery List Screen

**Purpose:** Generate shopping list

**Layout:**

* Categorized sections:  
  * Produce  
  * Meat  
  * Dairy  
  * Pantry  
* Checkbox next to each item  
* Buttons:  
  * Clear List  
  * Regenerate List  

**Functionality:**

* Automatically pulls ingredients from planned meals  
* Allows real-time item tracking while shopping  

---

## 5. Navigation Structure

* Persistent bottom navigation bar across all screens  
* Simple navigation flow:  
  * Home → Planner → Grocery → Recipes → Settings  

---

## Alternative Wireframe (User Flow Design)

**User Flow Steps:**

1. User opens app → Home Screen  
2. Selects “Plan Meals”  
3. Adds meals for the week  
4. App generates grocery list automatically  
5. User views grocery list while shopping  
6. Checks off items in real-time  

---

## Design Justification

Improves usability by:

* Keeping navigation simple and consistent  
* Reducing steps between planning and shopping  
* Connecting all features logically  
* Focusing on real-world use cases  

---

## Module 5 Progress Update

In Module 5, the project continued development by refining the app structure and preparing for implementation and repository updates.

### Updates Include:
- Reviewed and improved the overall app design and structure
- Expanded wireframe details to better reflect user flow
- Organized screens and navigation flow more clearly
- Prepared project for GitHub repository updates
- Continued planning for database integration and functionality implementation

This phase focused on improving clarity, usability, and preparing the app for final development and submission.

---

## Version Changelog

### Version 1.0 – Initial Concept (Module 1–2)
- Created initial project idea (Meal Planning App)
- Defined problem and solution
- Selected Android Studio as development environment
- Established core functionality (meal tracking, calorie tracking)
- Designed basic app structure and data model

---

### Version 2.0 – Structure & Design (Module 3–4)
- Expanded app functionality and features
- Developed detailed wireframes
- Defined navigation structure and user flow
- Improved UI/UX planning
- Organized screens (Home, Planner, Grocery, Recipes)

---

### Version 3.0 – Current Progress (Module 5)
- Refined app layout and usability
- Improved project organization and documentation
- Prepared GitHub repository for updates
- Structured app for easier implementation
- Finalized planning for core features and navigation

---

### Version 4.0 – Future Updates (Module 6–8)
- Implement full app functionality in Android Studio
- Connect UI to backend/data storage (SQLite or similar)
- Complete CRUD operations (add, edit, delete meals)
- Finalize GitHub repository with working code
- Update README with full project documentation
- Prepare final submission