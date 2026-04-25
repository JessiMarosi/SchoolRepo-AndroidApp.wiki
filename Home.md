# Android Meal Tracking App – DailyDish

---

## Project Description

DailyDish is a native Android application designed to help users track meals, nutrition, and daily dietary intake in a simple and structured way.

The app emphasizes ease of use while providing meaningful insights into short-term eating habits without storing unnecessary long-term personal data.

---

## Problem Addressed

Meal tracking is often inconsistent due to complexity or poor design. DailyDish solves this by:

- Providing a clean, simple interface  
- Allowing fast meal entry  
- Automatically calculating totals  
- Organizing meals by date  
- Limiting long-term data retention  
- Adding lightweight personalization  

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
- Shows daily meals (newest first)  
- Automatically calculates totals  
- Includes personalized greeting  

---

### Statistics System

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

- Displays “Welcome, [Name]”  
- Personalizes notifications  

---

### Settings System

Accessible via gear icon:

- Edit username  
- Toggle notifications on/off  
- Select color themes  

---

### Color Themes

- Purple Classic  
- Blue Calm  
- Green Fresh  
- Rose Warm  

Themes apply immediately and persist.

---

### Notification System

- Daily reminders  
- Android 13+ permission handling  
- Personalized messages  

---

### UX Improvements

- Delete confirmation dialog  
- Automatic meal deselection  
- Improved layout alignment  
- Standard Android icons  
- Consistent typography  

---

## Application Structure

### MainActivity

- Displays totals and meals  
- Handles navigation  
- Shows personalized greeting  

---

### AddMealActivity

- Add/edit meals  
- Cancel functionality  

---

### StatisticsActivity

- Displays aggregated data  

---

### OnboardingActivity

- First-time setup  

---

### SettingsActivity

- Manages preferences  

---

### ReminderReceiver

- Handles notifications  

---

## Data Storage

- SharedPreferences  
- Local device only  
- No external servers  

---

## Data Retention

- 30-day storage limit  
- Automatic cleanup  
- Privacy-focused design  

---

## Design Philosophy

- Simplicity over complexity  
- Fast interaction flow  
- Minimal friction  
- Clean UI  
- User-first design  

---

## Evolution of Design

Key improvements made during development:

- Reduced UI clutter by moving settings off main screen  
- Replaced repeated inputs with onboarding flow  
- Simplified notifications to ON/OFF toggle  
- Improved readability through alignment and font consistency  
- Replaced non-standard icons with standard Android patterns  
- Enabled real-time theme updates  

---

## Summary

DailyDish evolved from a basic meal tracker into a refined, user-focused Android application that demonstrates:

- Strong UI/UX design  
- Clean architecture  
- Practical Android development skills  
- Thoughtful feature selection  
- Privacy-conscious data handling  

The final product reflects real-world application development practices with a focus on usability, performance, and maintainability.