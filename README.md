# 📊 Excel Data Analysis Projects

A collection of hands-on Microsoft Excel projects completed as part of a **Data Analysis course**. Together they cover the typical analyst workflow in Excel: cleaning and organizing data, summarizing it with formulas and PivotTables, visualizing it in interactive dashboards, and supporting decisions with a decision tree.

---

## 📁 Repository Structure

```
.
├── general_project_1.xlsx   # Sales analysis & interactive dashboard (fruits & vegetables)
├── general_project_2.xlsx   # Electronics retail sales dashboard (21K+ rows)
├── general_project_3.xlsx   # Formulas & conditional formatting practice
├── Decision_Tree.xlsx       # Decision analysis using expected monetary value
└── README.md
```

---

## 🛒 Project 1 — Sales Analysis Dashboard
**File:** `general_project_1.xlsx`

### What it's about
An analysis of **213 sales orders from 2012** across **7 countries** (Australia, Canada, France, Germany, New Zealand, United Kingdom, United States). Each order records the product, category (Fruit or Vegetables), amount, date, and country. The goal is to find out where sales come from and which products drive them.

### What I used
- **PivotTables** (5 of them) to summarize sales by:
  - Country, with total amount and **% of grand total**
  - Country × Category (Fruit vs. Vegetables)
  - Country × Product
  - A **Report Filter** to isolate a single product (Beans) by country
- A **Calculated Field** (`Percentage`) shown as *% of Column Total*
- **Charts:** pie charts and clustered column charts built from the PivotTables
- **Sales Dashboard** sheet that combines 3 charts in one view
- **Slicer** (Product) and **Timeline** (Date) so the dashboard can be filtered interactively

### Highlights
- Total sales: **1,029,734** across the year
- The **United States** is the top market (~26% of sales), followed by the **United Kingdom** (~17%)
- **Banana** is the best-selling product; **Fruit** makes up roughly two-thirds of total sales

---

## 🔌 Project 2 — Electronics Company Sales Dashboard
**File:** `general_project_2.xlsx`

### What it's about
A larger dataset of **21,575 sales records** from an electronics retailer in the UK, covering **January–June 2017**. It includes **2 store brands** (Computech and MicroWorld), **97 towns**, **21 sales reps**, and **9 product categories** (Accessories, Cameras, Games, Laptops, Memory Cards, Mobile Phones, PCs, Printers, TVs). The project turns this raw data into a dashboard a manager could use to explore performance.

### What I used
- **Data preparation:** kept the original raw data sheet untouched, worked on a copy, and renamed columns for clarity (`Store Code` → `Town Code`, `Manager` → `Sales Rep`)
- **PivotTables:** `SalesByMonth` (per store), `SalesByStore` (% of total), `SalesByRep`, `SalesByCategory`
- **Charts:** column charts, a bar chart, and pie charts linked to the PivotTables
- **Dashboard** sheet that brings the charts together on one page
- **Slicers** (Sales Rep, Category, Store, Town) and a **Timeline** (Month) to filter every chart at once

### Highlights (computed from the raw data)
- Total sales: about **15.07M** over six months
- **Computech** accounts for roughly 69% of sales, **MicroWorld** for roughly 31%
- Top categories: **Memory Cards**, **Laptops**, and **Printers**; the lowest are **Games** and **TVs**

---

## 🧮 Project 3 — Formulas & Conditional Formatting
**File:** `general_project_3.xlsx`

### What it's about
Two practice sheets that cover core Excel skills on small datasets.

**Sheet 1: Community Information** — 43 people with gender, age, region, and job status.
**Sheet 2: Conditional Formatting** — 20 mobile customers with age, operator (Vodafone, Etisalat, Orange), and bill amount.

### What I used
| Sheet | Tools |
|---|---|
| Community Information | `IF` (to generate a job status column), `COUNTIF` (people per region), `MAX` and `MIN` (oldest and youngest age) |
| Conditional Formatting | **Highlight Cells rule** (age > 45), **Text-contains rules** (a color per mobile operator), **Data Bars** (bill amount) |

---

## 🌳 Decision Tree — Decision Analysis
**File:** `Decision_Tree.xlsx`

### What it's about
A decision-analysis model that compares three options, **Repair**, **Replace**, or do **Neither**, by calculating the **Expected Monetary Value (EMV)** of each one. Each branch has probabilities and payoffs, and the model rolls them back to the decision node to choose the best option.

| Option | How the EMV is built | EMV |
|---|---|---|
| Repair | 60% × 3,000 + 40% × (−8,000) | **−1,400** |
| Replace | 60% × (−3,000) + 40% × (−7,000) | **−4,600** |
| Neither | 70% chance of damage (four damage levels, from −500 to −2,000), 30% chance of no damage | **−1,050** |

**Result:** "Neither" has the least negative EMV (−1,050), so it is the best option under these assumptions.

### What I used
- A **decision tree add-in** (TreePlan-style) to draw the tree structure
- Formulas for **expected value** (`SUM` of probability × payoff)
- A **probability check** with `IF` and `ABS` so each branch's probabilities must add up to 100%
- `MAX` to pick the best decision

---

## 🛠️ Skills Demonstrated

- Data organization and cleaning
- PivotTables and calculated fields
- Charts and dashboard design
- Slicers and Timelines for interactivity
- Excel functions: `IF`, `COUNTIF`, `MAX`, `MIN`, `SUM`, `ABS`
- Conditional formatting (rules and data bars)
- Decision analysis and expected value

---

## ▶️ How to Open the Projects

1. Download or clone the repository.
2. Open the `.xlsx` files in **Microsoft Excel** (desktop version recommended).
3. Slicers, Timelines, and PivotTables work best in Excel 2013 or later. Some features may not display correctly in Google Sheets or LibreOffice.

---

## 👤 Author

**[Diaa Maher]**
Data Analysis Course Project
[LinkedIn](https://www.linkedin.com/in/diaa-maher-1a0430235)  
