# MONEY---save
POCKET MONEY AND SAVING TRACKER
# MoneyWise – Pocket Money and Savings Tracker 

## Overview
**MoneyWise** is a responsive, client-side personal finance web application designed for students to manage pocket money, track daily spending across categories, and achieve savings goals with live daily guidance.

## Six Mandatory Features
1. **F1 – Add Transaction:** Add Money In (Income) and Money Out (Expense) entries in Indian Rupees (₹) with date, category, amount, and optional notes. Includes strict input validation blocking blank required fields, amounts <= 0, invalid dates, and future dates.
2. **F2 – Saved History:** Displays all transactions sorted newest-first and stores every record in browser `localStorage` so data remains intact across page refreshes and browser restarts.
3. **F3 – Edit and Delete:** Edit any transaction via a validated modal or delete with confirmation. All KPIs, charts, progress bars, and alerts update immediately.
4. **F4 – Search and Filter:** Real-time keyword search by note or category, plus filters for Transaction Type (Income/Expense), Category, and Date Range.
5. **F5 – Goal and Dashboard:** Displays Total Money Received, Total Money Spent, Current Balance, Last 7 Days Spending, a visual Savings Goal Progress Bar, and an HTML5 Canvas Spending-by-Category Donut Chart.
6. **F6 – Smart Alerts:**
   - *Daily Savings Alert:* Calculates daily savings required (`Math.ceil(Remaining Savings / Days Remaining)`) and handles completed goals, due-today targets, and past target dates.
   - *Category Spending Alert:* Dynamically identifies the highest spending category and its exact percentage of total expenses.

## Bonus Features
- **Monthly Spending Budget:** Set a monthly spending limit in ₹ with color-coded progress feedback.
- **No-Spend Streak:** Tracks consecutive ₹0-expense days (current & best streak).
- **Savings Milestones & Badges:** 6 dynamic badges that unlock automatically as you save and track.

## Technologies & Libraries Used
- **HTML5 & Semantic Markup**
- **CSS3 & Tailwind CSS (CDN)** for responsive mobile-first layouts
- **Vanilla JavaScript (ES6+)** for state management, financial calculations, and DOM rendering
- **HTML5 Canvas API** for the Spending-by-Category Donut Chart
- **Browser LocalStorage** for offline-first data persistence

