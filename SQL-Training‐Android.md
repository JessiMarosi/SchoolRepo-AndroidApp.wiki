# SQLite Training Guide (Using My DailyDish App)

## 👋 Introduction

For this project, I built an Android app called **DailyDish**, which helps users track meals, nutrition, and daily intake. While building it, I realized how important data storage really is — not just for saving data, but for making the app actually *useful*.

This guide explains how databases (specifically SQLite) fit into Android development, using my app as a real example.

---

## 🧠 Why Databases Matter in App Design

At a basic level, apps need to remember things. But once you go beyond simple storage, databases become critical.

In my app, I’m not just saving meals — I’m:
- Tracking them by **date**
- Calculating **daily totals**
- Generating **weekly, monthly, and yearly statistics**

That kind of functionality requires structured data.

Without a database (or database-like structure), you can’t:
- Organize data properly  
- Query it efficiently  
- Scale your app later  

---

## ⚙️ What I’m Using vs What I *Should* Use

### ✅ Current Setup (What I built)
Right now, my app uses:
- `SharedPreferences` (simple local storage)

This works because:
- My app is still relatively small  
- Data is lightweight  
- It’s quick to implement  

---

### 🚀 Future Upgrade (What I designed for)
The app is structured so it can move to:

👉 **SQLite**

Why?
- Better for structured data  
- Supports queries (like “give me meals for this week”)  
- Scales much better  

This follows Android’s recommended approach for data storage.

---

## 🗄️ SQLite Basics (Simple Explanation)

SQLite is basically a **local database built into Android**.

Think of it like an Excel sheet:
- Rows = meals  
- Columns = data (calories, protein, etc.)

---

## 📊 Example: My App’s Data Model

If I convert my app to SQLite, I’d use a table like this:

Meals Table:
- id (primary key)  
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

This lets me:
- Pull meals by date  
- Calculate totals  
- Track trends over time  

---

## 🔁 CRUD Operations (How Apps Actually Work)

Every app that uses data relies on CRUD:

### ➕ Create
Add a meal

### 📖 Read
Display meals (daily view, stats)

### ✏️ Update
Edit a meal

### ❌ Delete
Remove a meal

In my app:
- Add screen = Create  
- Main screen = Read  
- Edit button = Update  
- Delete button = Delete  

---

## 🎨 How UI (Wireframes) Connect to the Database

This part clicked for me while building the app.

Your UI actually **controls your database design**.

### Example from my app:

- **Add Meal Screen** → inserts data  
- **Main Screen** → shows meals for *today*  
- **Statistics Screen** → runs calculations over time  

So before you even build the database, your wireframes already define:
- what data you need  
- how it’s grouped  
- how it’s used  

---

## 🧪 Forensics + Databases (This Was Actually Interesting)

Databases aren’t just for apps — they’re also used in **digital forensics**.

Why?

Because they store:
- structured data  
- timestamps  
- user behavior  

In my app:
- Every meal is tied to a **date**
- Over time, that builds a **timeline**

That means you could:
- analyze habits  
- detect patterns  
- reconstruct behavior  

That’s exactly what forensic analysis does — just on a larger scale.

---

## ☁️ Where GCP Comes In

Right now everything is local, but if I wanted to scale this app:

I could use **Google Cloud Platform (GCP)** to:
- store data in the cloud  
- sync across devices  
- back up user data  
- run analytics  

Example:
- Replace local storage with **Firebase Firestore**
- Let users log in and track meals across devices  

---

## 🧩 Final Thoughts

What I learned from this:

- Databases are not optional — they’re foundational  
- UI design and data design are directly connected  
- Planning for scalability early makes a huge difference  

My app started simple, but by structuring it correctly, it can easily evolve into something much more advanced.

---

## 🔗 Reference

Android SQLite Training:  
https://developer.android.com/training/data-storage/sqlite