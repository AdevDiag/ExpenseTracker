# Expense Tracker

A comprehensive financial management application that tracks income and expenses with real-time data visualization.
This project features interactive financial dashboards, automated reporting through charts,
and the ability to export financial data to Excel.

---

## Features

- Complete Income and Expense tracking with category management  
- Interactive data visualization using Recharts (Bar, Line, and Pie charts)  
- Financial overview dashboard with last 30 days expense analysis 
- Data export functionality to Excel (.xlsx) format  
- Secure user authentication with profile photo management
- Responsive layouts including SideMenu and Modal-driven forms
- Real-time notifications and feedback for transaction actions

---

## Tech Stack

- **Frontend:** React 18, Tailwind CSS 4, Recharts
- **Backend:** Node.js, Express, MongoDB, Mongoose  
- **Other:** JWT, Multer (Image Uploads), XLSX (Excel Export), React Hot Toast, Axios
---


## Installation

1. Clone the repo:
```bash
git clone https://github.com/AdevDiag/ExpenseTracker.git
cd ExpenseTracker

cd backend
npm install
# set MONGODB_URL, JWT_SECRET, and CLIENT_URL in .env
npm run dev


cd ../frontend
npm install
npm run dev
