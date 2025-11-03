# 📊 BizSync Analytics — Intelligent Business Dashboard

**BizSync Analytics** is a full-stack Business Intelligence (BI) Dashboard designed to help organizations visualize real-time business performance, track KPIs, and make data-driven decisions efficiently.  
It integrates a responsive **frontend** (HTML + Tailwind + Chart.js) with a **Node.js + Express + MySQL** backend API.

---

## 🚀 Features

- **Real-Time Analytics:** Displays KPIs like revenue, orders, and customers in real time.  
- **Interactive Dashboards:** Multiple charts (bar, line, doughnut, pie) powered by Chart.js.  
- **Advanced Query Filters:** Filter analytics by region, product, sales channel, or category.  
- **Dynamic Data Loading:** Uses REST APIs to fetch MySQL data with live updates.  
- **Dark/Light Mode:** Elegant switch between dark and light themes.  
- **Responsive UI:** Built with Tailwind CSS for perfect scaling on desktop or mobile.  
- **Modular API Design:** RESTful endpoints for KPIs, charts, and metadata.

---

## 🏗️ Project Structure

├── index.html # Main dashboard UI
├── blog.html # Project info/landing page
├── server.js # Node.js + Express backend server
├── package.json # Dependencies and scripts
├── package-lock.json # Dependency lock file
└── /data (optional) # MySQL dataset for analytics_db

---

## ⚙️ Technologies Used

### **Frontend**
- HTML5, CSS3, JavaScript (ES6)
- Tailwind CSS (via CDN)
- Bootstrap 5 (for blog page styling)
- Chart.js 4.4 + chartjs-plugin-datalabels
- AOS (Animate on Scroll)

### **Backend**
- Node.js + Express 5  
- MySQL2 (Promise-based driver)  
- CORS enabled API  

### **Database**
- MySQL database named **analytics_db**
- Table: **sales_data**
  - Columns:  
    `order_id`, `customer_id`, `order_date`, `region`,  
    `product_name`, `product_category`, `sales_channel`,  
    `customer_tier`, `revenue`

---

## 🧠 API Endpoints

| Endpoint | Description |
|-----------|--------------|
| `/api/kpis` | Returns total revenue, orders, customers, and growth rate |
| `/api/sales` | Returns monthly revenue data |
| `/api/products` | Returns top 5 products by revenue |
| `/api/regions` | Returns revenue breakdown by region |
| `/api/channels` | Returns revenue by sales channel |
| `/api/tiers` | Returns revenue distribution by customer tier |
| `/api/metadata` | Returns lists of regions, products, channels, and categories for dropdowns |

---

## 💾 Setup & Installation

### **1️⃣ Prerequisites**
- Node.js 18+  
- MySQL Server  
- npm (Node Package Manager)
