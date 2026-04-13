# Android Meal Tracking App – DailyDish

---

## Project Description

DailyDish is a native Android application designed to help users track meals, nutrition, and daily dietary intake in a simple and structured way. The app focuses on ease of use while providing meaningful insights into short-term eating habits without unnecessarily storing excessive long-term personal data.

---

## Problem Addressed

Meal tracking is often inconsistent due to complexity, lack of structure, or poor user experience. DailyDish solves this by:

- Providing a clean, simple interface  
- Allowing fast meal entry  
- Automatically calculating totals  
- Organizing meals by date  
- Limiting long-term data retention for privacy  

---

## Platform

- Native Android Application  
- Developed using Android Studio  
- Language: Java  
- UI: XML Layouts  

---

## Core Functionality (Implemented)

### Meal Management (CRUD)

- Add meals  
- Edit existing meals  
- Delete meals  

---

### Nutrition Tracking

Each meal tracks:

- Calories  
- Protein (g)  
- Carbohydrates (g)  
- Sugar (g)  
- Fat (g)  
- Water (oz)  
- Soda (oz)  

---

### Daily Tracking

- Meals are stored by date  
- Main screen displays current day only  
- Automatically calculates totals  

---

### Statistics System

- Weekly totals  
- Monthly totals  
- Annual totals  

---

## Application Structure

### Activities

#### MainActivity

- Displays daily totals  
- Displays meals for current date  
- Navigation to Add/Edit and Statistics  

#### AddMealActivity

- Input form for meals  
- Supports adding and editing  
- Includes cancel functionality  

#### StatisticsActivity

- Displays weekly, monthly, and yearly totals  
- Includes navigation back to home  

---

## UI / UX Design

The application uses a clean, modern design with:

- Card-style sections for readability  
- Clearly labeled input fields with units (g, oz)  
- Scrollable layouts for accessibility  
- Consistent button styling  
- Minimal navigation complexity  

---

## Design Goals

- Reduce user friction  
- Improve clarity of nutritional data  
- Provide fast data entry  
- Maintain privacy-conscious data retention  

---

## Data Model

Each meal includes:

- Meal Name  
- Category (Breakfast, Lunch, Dinner, Snack)  
- Calories  
- Protein  
- Carbs  
- Sugar  
- Fat  
- Water Intake  
- Soda Intake  
- Date  

---

## Data Storage Approach

DailyDish uses:

- SharedPreferences local storage  
- Serialized meal data saved directly on device  
- No cloud storage or external server communication  

---

## Data Retention Policy

To improve privacy and reduce unnecessary long-term storage:

- Meal history is retained for **30 days only**  
- Records older than 30 days are automatically removed  
- Users maintain short-term trend visibility while minimizing stored behavioral data  

---

## Architecture Concepts (Jetpack Alignment)

The app follows key Android architecture principles:

- Separation of concerns  
- Lifecycle-aware activity structure  
- Modular feature design  
- Clear UI-to-data flow  

---

## Wireframes vs Implementation

Originally designed as a broader meal-planning system, the project evolved into a streamlined tracking and analytics application.

### What Changed

- Focus shifted from planning → tracking/analytics  
- Added detailed nutrition tracking  
- Implemented statistics calculations  
- Simplified navigation for usability  
- Improved privacy/data handling strategy  

---

## Version Changelog

### Version 1.0 – Concept

- Defined app idea  
- Established problem/solution  
- Planned features and structure  

### Version 2.0 – Design

- Created wireframes  
- Defined navigation and UI structure  
- Planned data model  

### Version 3.0 – Implementation

- Built full Android application  
- Implemented CRUD operations  
- Added persistent storage  
- Added nutritional tracking  
- Added statistics  

### Version 4.0 – Current

- Improved UI/UX  
- Added cancel/home navigation  
- Refined layouts  
- Implemented GitHub repository integration  

### Version 5.0 – Privacy/Data Enhancement

- Introduced 30-day retention model  
- Limited long-term storage of behavioral data  
- Improved privacy-conscious design philosophy  

---

## Future Enhancements

Potential future enhancements include:

- SQLite database implementation  
- User authentication  
- Recipe/grocery integration  
- Data visualization (charts/graphs)  

---

## GitHub Repository

https://github.com/JessiMarosi/SchoolRepo-AndroidApp

---

## Summary

DailyDish demonstrates how application design, data management, and user experience work together to create a functional mobile application. The project evolved from a conceptual design into a working system that applies real-world development practices, including modular architecture, local data persistence, privacy-conscious retention policies, and user-focused design.