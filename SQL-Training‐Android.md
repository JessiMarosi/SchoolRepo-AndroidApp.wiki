# SQLite Training Guide (Using My DailyDish App)

---

## Introduction

For this project, I built an Android app called DailyDish, which helps users track meals, nutrition, and daily intake. Through development, I learned that data storage is a critical part of app design because apps must manage information efficiently while also protecting user data responsibly.

This guide explains how databases fit into Android development using my app as a practical example.

---

## Why Databases Matter in App Design

Apps need a way to remember and organize information.

In DailyDish, the app:

- Tracks meals by date  
- Calculates daily totals  
- Generates weekly/monthly/yearly statistics  

Without structured data storage, this would not be possible.

Databases help apps:

- Organize data efficiently  
- Query records quickly  
- Scale for larger datasets  
- Maintain structured relationships between information  

---

## Current Storage Method

Right now, my app uses:

- SharedPreferences local storage  

This works because:

- The app is lightweight  
- Data volume is small  
- Storage needs are simple  

---

## Why SQLite May Be Better Later

SQLite is Android’s built-in relational database system.

Benefits include:

- Better structured querying  
- Improved scalability  
- Faster filtering/searching  
- Easier analytics processing  

---

## SQLite Example Table Structure

If my app moved to SQLite, the meals table could contain:

- id  
- name  
- category  
- calories  
- protein  
- carbs  
- sugar  
- fat  
- water  
- soda  
- date  

---

## CRUD Operations

Most applications rely on CRUD:

### Create
Add a meal  

### Read
Display saved meals/statistics  

### Update
Edit a meal  

### Delete
Remove a meal  

My app currently uses all four operations.

---

## How Wireframes Connect to Databases

UI planning directly affects database design.

Example:

- Add Meal Screen → creates records  
- Main Screen → reads/display records  
- Statistics Screen → analyzes stored records  

This demonstrates how wireframes help define:

- what data is needed  
- how it is grouped  
- how users interact with stored data  

---

## Privacy and Data Retention

A key design consideration in app development is responsible data storage.

For DailyDish:

- Meal data is stored locally only  
- No cloud/server transmission occurs  
- Data is automatically removed after 30 days  

This helps:

- reduce unnecessary long-term storage  
- improve user privacy  
- minimize retained behavioral history  

---

## Forensics and Databases

Databases are important in digital forensics because they preserve:

- timestamps  
- structured records  
- user behavior history  

In my app:

- Meals are timestamped by date  
- Usage creates behavioral records over time  

This mirrors forensic principles where investigators use stored data to:

- reconstruct timelines  
- analyze habits  
- detect patterns  

---

## Final Thoughts

What I learned:

- Databases are foundational to app design  
- UI and database structure are closely connected  
- Planning storage architecture early improves scalability  
- Responsible data retention is critical in secure development  

DailyDish currently uses lightweight storage but is structured for future database expansion if needed.

---

## Reference

Android SQLite Training:  
https://developer.android.com/training/data-storage/sqlite