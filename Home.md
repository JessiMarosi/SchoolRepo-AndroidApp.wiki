# Android Meal Tracking App – DailyDish

---

## Project Description

DailyDish is a native Android application designed to help users track meals, nutrition, and daily dietary intake in a simple and structured way.

The app emphasizes ease of use while providing meaningful insights into short-term eating habits without storing unnecessary long-term personal data.

---

## Problem Addressed

Meal tracking is often inconsistent due to complexity or poor design. DailyDish solves this by:

- Providing a clean interface  
- Allowing fast meal entry  
- Automatically calculating totals  
- Organizing meals by date  
- Limiting long-term data storage  
- Adding personalization  

---

## Platform

- Native Android Application  
- Android Studio  
- Java  
- XML Layouts  

---

## Core Functionality

### Meal Management

- Add meals  
- Edit meals  
- Delete meals (with confirmation)  

---

### Nutrition Tracking

Each meal tracks:

- Calories  
- Protein  
- Carbs  
- Sugar  
- Fat  
- Water  
- Soda  

---

### Daily Tracking

- Displays current date  
- Shows meals (newest first)  
- Calculates totals  
- Personalized greeting  

---

### Statistics

- Weekly totals  
- Monthly totals  
- Annual totals  

---

## New Features & Enhancements

### Onboarding System

- One-time user setup  
- Captures username  
- Prevents repeated prompts  

---

### Personalization

- Welcome message with user name  
- Personalized notifications  

---

### Settings System

Accessible via gear icon:

- Edit username  
- Toggle notifications  
- Select color theme  

---

### Color Themes

- Purple Classic  
- Blue Calm  
- Green Fresh  
- Rose Warm  

Themes apply instantly and persist.

---

### Push Notification System

- Daily push notification scheduled for **7:00 PM (user’s local time)**  
- Android 13+ runtime permission handling  
- Personalized messages using stored username  

The timing aligns with end-of-day routines to encourage users to complete meal tracking before the day resets, improving consistency without being disruptive.

---

### UX Improvements

- Delete confirmation dialog  
- Automatic deselection  
- Improved layout alignment  
- Standard settings icon  
- Consistent typography  

---

## Application Structure

### MainActivity
Handles UI, totals, and navigation

### AddMealActivity
Handles adding/editing meals

### StatisticsActivity
Displays data summaries

### OnboardingActivity
Handles first-time setup

### SettingsActivity
Handles user preferences

### ReminderReceiver
Handles push notifications

---

## Data Storage

- SharedPreferences  
- Local device only  

---

## Data Retention

- 30-day storage limit  
- Automatic cleanup  
- Privacy-focused  

---

## Design Philosophy

- Simplicity over complexity  
- Fast interaction  
- Clean UI  
- User-first design  
- Features aligned with real-world behavior (e.g., 7 PM reminder timing)

---

## Summary

DailyDish evolved into a polished Android application demonstrating:

- Strong UI/UX design  
- Clean architecture  
- Practical development skills  
- Thoughtful feature design  
- Push notification implementation  
- Privacy-conscious data handling  

The final product reflects real-world mobile development practices focused on usability, performance, and maintainability.