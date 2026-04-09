# Android Meal Tracking App – DailyDish

## Project Description

DailyDish is a native Android application designed to help users track meals, nutrition, and daily intake in a simple and structured way. The app focuses on ease of use while providing meaningful insights into daily and long-term dietary habits.

---

## Problem Addressed

Meal tracking is often inconsistent due to complexity, lack of structure, or poor user experience. DailyDish solves this by:

* Providing a clean, simple interface
* Allowing fast meal entry
* Automatically calculating totals
* Storing data by date for long-term tracking

---

## Platform

* Native Android Application
* Developed using Android Studio
* Language: Java
* UI: XML Layouts

---

## Core Functionality (Implemented)

### Meal Management (CRUD)

* Add meals
* Edit existing meals
* Delete meals

### Nutrition Tracking

Each meal tracks:

* Calories
* Protein (g)
* Carbohydrates (g)
* Sugar (g)
* Fat (g)
* Water (oz)
* Soda (oz)

### Daily Tracking

* Meals are stored by date
* Main screen displays **current day only**
* Automatically calculates totals

### Statistics System

* Weekly totals
* Monthly totals
* Annual totals

### Persistent Storage

* Data is stored locally using **SharedPreferences**
* Data persists between app sessions

---

## Application Structure

### Activities

**MainActivity**

* Displays daily totals
* Displays meals for the current date
* Navigation to Add/Edit and Statistics

**AddMealActivity**

* Input form for meals
* Supports both adding and editing
* Includes cancel functionality

**StatisticsActivity**

* Displays weekly, monthly, and yearly totals
* Includes navigation back to home

---

## UI / UX Design

The application uses a clean, modern design with:

* Card-style sections for readability
* Clearly labeled input fields with units (g, oz)
* Scrollable layouts for accessibility
* Consistent button styling
* Minimal navigation complexity

### Design Goals

* Reduce user friction
* Improve clarity of nutritional data
* Provide fast data entry

---

## Data Model

Each meal includes:

* Meal Name
* Category (Breakfast, Lunch, Dinner, Snack)
* Calories
* Protein
* Carbs
* Sugar
* Fat
* Water Intake
* Soda Intake
* Date

---

## Data Storage Approach

Currently implemented using:

### SharedPreferences

* Stores meals as serialized data
* Lightweight and efficient for local storage
* Supports persistence across sessions

### Future Upgrade Path

* SQLite database integration
* Structured querying for analytics
* Potential cloud sync (GCP integration)

---

## Architecture Concepts (Jetpack Alignment)

The app follows key Android architecture principles:

* Separation of concerns (Activities per feature)
* Lifecycle-aware design
* Scalable structure for future expansion
* Clear UI-to-data flow

---

## Wireframes vs Implementation

Originally designed as a multi-screen planning system, the project evolved into a **fully functional daily tracking app**.

### What Changed:

* Focus shifted from planning → tracking + analytics
* Added detailed nutrition tracking
* Implemented real-time statistics
* Simplified navigation for usability

---

## Version Changelog

### Version 1.0 – Concept

* Defined app idea
* Established problem and solution
* Planned features and structure

### Version 2.0 – Design

* Created wireframes
* Defined navigation and UI structure
* Planned data model

### Version 3.0 – Implementation

* Built full Android application
* Implemented CRUD operations
* Added persistent storage
* Added nutritional tracking
* Added statistics (weekly/monthly/yearly)

### Version 4.0 – Current

* Improved UI/UX design
* Added cancel/home navigation
* Refined layout and usability
* Prepared GitHub integration

---

## Future Enhancements

* SQLite database implementation
* Cloud sync using Google Cloud Platform (GCP)
* User authentication
* Recipe and grocery list integration
* Data visualization (charts/graphs)

---

## GitHub Repository

https://github.com/JessiMarosi/SchoolRepo-AndroidApp

---

## Summary

DailyDish demonstrates how application design, data management, and user experience must work together to create a functional mobile application. The project evolved from a conceptual design into a working system that applies real-world development practices, including data persistence, modular architecture, and user-focused design.
