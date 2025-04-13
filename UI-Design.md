# 🌿 Gardening Tracker - Console UI Design

## 🌼 Main Menu

> `🔸 Welcome to Garden Tracker 🔸 `

> `1️⃣ Track Plant Health`

> `2️⃣ Log Planting Date`

> `3️⃣ Manage Inventory`

> `4️⃣ Schedule Gardening Tasks`

> `5️⃣ View Summary`

> `6️⃣ Exit`


---

## 🩺 1. Track Plant Health

**Steps:**

1. User selects **"Track Plant Health"** from the menu  
2. System asks for the **plant name**  
3. User enters the name (e.g. `Tomato Plant`)  
4. System prompts for **observation details**  
5. User enters the condition (e.g. `Yellow leaves, slightly wilted`)  
6. System asks for any **maintenance action taken** (e.g. `Watered, Added Fertilizer`)  
7. Entry is saved and confirmed  

**Example Output:**

> `Enter plant name: Tomato Plant`

> `Describe the condition: Yellow leaves, slightly wilted`

> `Action taken: Watered, Added Fertilizer`

> `✅ Health log added for 'Tomato Plant'.`


---

## 🌱 2. Log Planting Date

**Steps:**

1. User selects **"Log Planting Date"**  
2. System asks for **plant type** (e.g., `Tulip Bulbs`)  
3. System asks for **planting location** and **date**  
4. User inputs details  
5. System asks to **set up reminders** (Y/N)  
6. If yes, user selects **care type and frequency**  
7. System confirms the setup  

**Example Output:**

> `Enter plant type: Tulip Bulbs`

> `Enter planting location: Front Garden`

> `Enter planting date (YYYY-MM-DD): 2025-04-12`

> `Set reminders for care tasks? (Y/N): Y`

> `Select care task: Watering`

> `Frequency (daily/weekly/monthly): Weekly`

> `✅ Planting log and reminders set for 'Tulip Bulbs'.`


---

## 🧺 3. Manage Inventory

**Steps:**

1. User selects **"Manage Inventory"**  
2. System shows options:  
   - A: Add Item  
   - U: Update Item  
   - D: Delete Item  
   - V: View Inventory  
3. Follow-up prompts based on the selected option  

**Example Output (Add Item):**

> `Enter item name: Organic Fertilizer`

> `Enter quantity: 3 bags`

> `Enter purchase date: 2025-04-01`

> `Enter expiration date (if any): 2025-09-01`

> `✅ Item 'Organic Fertilizer' added to inventory.`


---

## ⏰ 4. Schedule Gardening Tasks

**Steps:**

1. User selects **"Schedule Gardening Tasks"**  
2. System asks for **task description** (e.g. `Spray Neem Oil for pests`)  
3. System asks for **start date** and **frequency**  
4. User can enter **optional notes**  
5. System saves the reminder  

**Example Output:**

> `Enter task name: Spray Neem Oil`

> `Start date: 2025-04-14`

> `Frequency (daily/weekly/monthly): Weekly`

> `✅ Reminder created for 'Spray Neem Oil'.`


---

## 📊 5. View Summary

**Steps:**

1. User selects **"View Summary"**  
2. System asks:  
   - View all logs (A)  
   - View specific section (S)  
3. For specific section, user selects from:  
   - Plant Health Logs  
   - Planting Dates  
   - Inventory  
   - Tasks  
4. System displays the relevant entries  

**Example Output:**

> `📋 Summary for Plant Health Logs:`

> `Tomato Plant (2025-04-11): Yellow leaves, watered`

> `Basil (2025-04-10): Healthy, fertilized`
