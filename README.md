# 🚀 SQL MASTER PROJECT – Data Management System 💾

> 🔥 A complete hands-on SQL project covering **real-world database operations** with clean structure and practical queries.

---

## 🌟 Project Highlights

✨ Beginner-friendly
✨ Real database simulation
✨ Covers all important SQL concepts
✨ Includes visual outputs (screenshots)

---

## 🧩 Database Architecture

This project is built using **4 main tables**:

```
Customers  →  Orders  →  Order_Details
                ↓
             Products
```

---

# 👤 1. CUSTOMER MANAGEMENT

📌 This module handles customer data like name, email, and location.

### 🔧 Features:

✔ Add new customers
✔ Update customer address
✔ Delete unwanted records
✔ Search customers

---

## 📸 Visual Output

🟢 Customer Data
![Customers](cs.1.png)

🟡 Update Operation
![Update](cs.2.png)

🔴 Delete Operation
![Delete](cs.3.png)

🔵 Filter Result
![Filter](cs.4.png)

---

# 🛒 2. ORDER PROCESSING SYSTEM

📌 This module tracks customer orders and their values.

### 🔧 Features:

✔ View customer orders
✔ Modify order amount
✔ Delete orders
✔ Perform data analysis

---

## 📸 Visual Output

📥 Orders Selected
![Orders](01.png)

✏ Updated Amount
![Update](o2.png)

❌ Deleted Order
![Delete](03.png)

📊 Final Orders Table
![Final](04.png)

---

# 📦 3. PRODUCT MANAGEMENT

📌 This module manages product pricing and availability.

### 🔧 Features:

✔ Sort products by price
✔ Filter products in range
✔ Identify highest & lowest price

---

## 📸 Visual Output

📈 Sorted Products
![Sorted](t1.png)

🎯 Price Range Filter
![Filter](t2.png)

📊 Price Analysis
![Analysis](t3.png)

---

# 📊 4. SALES ANALYTICS (ORDER DETAILS)

📌 This is the most important module for **business insights** 💡

### 🔧 Features:

✔ View order-wise product details
✔ Calculate total revenue
✔ Find top-selling products
✔ Analyze product performance

---

## 📸 Visual Output

📦 Order Details
![Details](L1.png)

💰 Total Revenue
![Revenue](L2.png)

🏆 Top Products
![Top](L3.png)

---

## 🔥 Advanced Analysis (NEW)

### 📌 Product Sales Count

This query calculates how many times each product is sold:

```sql
SELECT ProductID, COUNT(*) AS TimesSold
FROM order_detalis
GROUP BY ProductID;
```

📊 Output:

![Times Sold](t4.png)

---

# ⚙️ Tech Stack

* 🐬 MySQL
* 💻 SQL Queries
* 📊 Data Analysis

---

# 🧠 Concepts Covered

| Concept       | Usage                  |
| ------------- | ---------------------- |
| CRUD          | Insert, Update, Delete |
| WHERE         | Filtering data         |
| ORDER BY      | Sorting                |
| GROUP BY      | Data grouping          |
| COUNT, SUM    | Analysis               |
| MAX, MIN, AVG | Statistics             |

---

# 📂 Project File

👉 Complete SQL Script:


---

# 🎓 Learning Outcome

After completing this project, you will be able to:

✔ Design database tables
✔ Perform CRUD operations
✔ Analyze data using SQL
✔ Build real-world mini systems

---

# 👨‍💻 Author

**Dhruv Prajapati** 🚀
🎓 BCA Student | Future Developer

---

# ⭐ Final Words

💡 This project is a **strong foundation for SQL learning**
📈 Helps in exams, viva, and interviews

👉 Keep practicing
👉 Build more projects
👉 Become SQL Expert 🔥

