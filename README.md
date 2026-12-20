# Online Food Ordering System Analysis

> This project demonstrates how to analyze online food ordering data to understand customer behavior, order performance, revenue, and popular food items.

## 1. Project Title

**Online Food Ordering System Analysis: Understanding Customer Behavior, Orders, and Revenue**

This project explores online food ordering data to understand customer purchasing behavior, identify popular food items, analyze order trends, and evaluate business performance. The results can help restaurants improve their services and make better business decisions.

## 2. Demo Link

- **Interactive dashboard:** https://www.smartsheet.com/
- **Project notebook:** https://www.smartsheet.com/
- **GitHub repository:** https://github.com/ingsunchhay/HomeworkW1.git

> Replace the example links with your actual project links.

## 3. Table of Contents

- [Business Understanding](#4-business-understanding)
- [Data Understanding](#5-data-understanding)
- [Screenshots of Visualizations/Results](#6-screenshots-of-visualizationsresults)
- [Technologies](#7-technologies)
- [Setup](#8-setup)
- [Approach](#9-approach)
- [Status](#10-status)
- [Credits](#11-credits)

## 4. Business Understanding

### Background

Online food ordering has become a popular way for customers to purchase meals. Restaurants need to understand customer preferences, popular food items, delivery performance, and sales trends to improve their business.

Analyzing order data can help restaurants identify opportunities, improve customer satisfaction, and increase revenue.

### Problem Statement

The restaurant does not have a clear overview of its online food ordering performance. It needs data analysis to answer questions such as:

- Which food items are ordered the most?
- Which food categories generate the highest revenue?
- What time of day do customers place the most orders?
- Which payment methods are most popular?
- How long does food delivery usually take?
- How do customer orders change over time?

### Project Objectives

1. Analyze the total number of orders and revenue.
2. Identify the most popular food items and categories.
3. Understand customer ordering behavior.
4. Analyze order trends by day and month.
5. Evaluate delivery performance.
6. Present results through clear visualizations to support business decisions.

### Business Recommendations

The following are example recommendations, not actual findings:

- Promote popular food items to attract more customers.
- Create special offers during periods with fewer orders.
- Improve delivery services to reduce waiting times.
- Provide multiple payment options for customers.
- Use customer ordering patterns to improve restaurant planning.

## 5. Data Understanding

### Dataset Overview

For this example, assume the project uses a CSV file named `food_orders.csv` containing online food ordering transactions.

| Item | Example description |
|---|---|
| File name | `food_orders.csv` |
| Format | CSV |
| Unit of analysis | One row per food order |
| Example fields | Order ID, Customer ID, Order Date, Food Item, Category, Quantity, Price, Payment Method, Delivery Time |
| Data source | Add the actual dataset provider and URL |

### Important Variables

| Variable | Description |
|---|---|
| `Order ID` | Unique order identification |
| `Customer ID` | Unique customer identification |
| `Order Date` | Date the customer placed an order |
| `Food Item` | Name of the ordered food |
| `Category` | Food category |
| `Quantity` | Number of items ordered |
| `Price` | Price of the food |
| `Total Amount` | Total value of the order |
| `Payment Method` | Method used to pay |
| `Delivery Time` | Time taken to deliver the order |
| `Order Status` | Current order status |

### Data Preparation

The analysis may include these preparation steps:

- Check and handle missing values.
- Remove or investigate duplicate orders.
- Convert order dates into date/time format.
- Check numeric columns for invalid values.
- Calculate total revenue.
- Create additional fields such as order month, order day, and average delivery time.

> Document the actual data quality issues and actions performed.

## 6. Screenshots of Visualizations/Results

Add your chart or dashboard images to an `images/` folder in the repository.

### Food Orders Overview

![Food orders overview](images/img1.webp)

### Monthly Order Trends

![Monthly order trends](images/img2.webp)

### Popular Food Items

![Popular food items](images/img3.webp)

### Revenue by Food Category

![Revenue by category](images/img4.webp)

### Results Summary

The following are fictional sample values for demonstration only. Replace them with actual results from your dataset.

| Metric | Illustrative value |
|---|---:|
| Total Orders | 5,000 |
| Total Revenue | $45,000 |
| Total Customers | 2,500 |
| Average Order Value | $9.00 |
| Average Delivery Time | 35 minutes |
| Most Popular Category | Fast Food |

## 7. Technologies

| Tool / technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Data exploration and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Git and GitHub | Version control and project hosting |

## 8. Setup

### Prerequisites

Install the following before starting:

- Python 3.10 or later
- Git
- Jupyter Notebook (optional if using VS Code)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/maoengsodung-code/home_word1.git
```

2. Open the project folder:

```bash
cd online-food-ordering-analysis
```

3. Create a virtual environment:

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Place the dataset at `data/food_orders.csv`.

6. Start Jupyter Notebook:

```bash
jupyter notebook
```

7. Open the project notebook and run the cells in order.

### Project Structure

```text
online-food-ordering-analysis/
├── data/
│   └── food_orders.csv
├── images/
│   ├── food-orders-overview.png
│   ├── monthly-order-trends.png
│   ├── popular-food-items.png
│   └── revenue-by-category.png
├── notebooks/
│   └── food_order_analysis.ipynb
├── requirements.txt
└── README.md
```

### `requirements.txt`

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## 9. Approach

The project follows a typical data analysis workflow:

1. **Ask:** Define the business problem, objectives, and analysis questions.
2. **Prepare:** Collect the online food ordering dataset and review its structure.
3. **Process:** Clean the data, handle missing values, and remove duplicates where appropriate.
4. **Analyze:** Calculate total orders, revenue, popular food items, and delivery performance.
5. **Share:** Present findings through charts, dashboards, and a written summary.
6. **Act:** Provide recommendations to improve restaurant performance and customer satisfaction.

## 10. Status

**Project status:** In progress

Planned tasks:

- [x] Create the project documentation.
- [ ] Add the actual dataset and source information.
- [ ] Complete data cleaning and exploratory analysis.
- [ ] Analyze customer ordering behavior.
- [ ] Create final visualizations or dashboard.
- [ ] Replace sample metrics with verified results.
- [ ] Publish the project and update the links.

Update this section to reflect the actual progress of your project.

## 11. Credits

### Author

**Maoeng Sodung**

Student interested in **Mobile Application Development** and **UX/UI Design**.

- **GitHub:** [@ingsunchhay](https://github.com/ingsunchhay)
- **Areas of interest:** Mobile application development, frontend and backend development, and user experience / user interface design.

### Project Resources

- **Dataset:** Add the dataset creator, provider, title, and source URL.
- **References:** Add tutorials, documentation, and other resources used.

Thank you to the dataset contributors and learning resources that support this learning project.
