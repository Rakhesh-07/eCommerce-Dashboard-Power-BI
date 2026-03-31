# eCommerce Dashboard (Power BI)

An interactive **Power BI eCommerce dashboard** built to analyze core retail KPIs such as **Sales, Orders, Customers, and Average Order Value (AOV)**.  
The report is designed to help users explore business performance across **time, payment methods, geography, categories, and products** through a clean and interactive dashboard experience.

## Project Overview

This project uses Power BI to transform raw eCommerce transaction data into a business-ready dashboard for reporting and decision-making.  
The dashboard enables users to:

* monitor high-level KPIs using summary cards
* track monthly sales trends
* analyze sales by payment method
* view geographic performance by country and continent
* compare product-level performance
* filter data by month and category
* toggle between alternate visuals using **bookmark navigator buttons**

A key highlight of this project is the use of **bookmarks** to switch between two views inside the same dashboard, improving usability and making the report more dynamic for presentations and stakeholder reviews.

## Dashboard Features

* **KPI Cards:** Customers, Orders, Sales, and AOV
* **Time Analysis:** Monthly sales trend visualization
* **Payment Analysis:** Sales by payment method
* **Geographic Analysis:** Sales by country and continent
* **Product Analysis:** Product-wise orders, sales, and AOV comparison
* **Interactive Filters:** Month and category slicers
* **Advanced Interactivity:** Bookmark navigator toggle between visuals
* **Custom Assets:** Product images, icons, and country flag mapping

## Dataset Details

The main dataset contains eCommerce transaction records with fields such as:

* Order ID
* Date
* Customer ID
* Product ID
* Product Name
* Category
* Quantity
* Price per Unit
* Total Sale Amount
* Payment Method
* Payment Status
* Country
* Continent

Additional supporting files were used for:

* product images
* country flags
* custom geographic mapping JSON
* custom dashboard icons/images

## Tools \& Skills Used

* **Power BI**
* **DAX**
* **Data Modeling**
* **Data Visualization**
* **Business Intelligence**
* **Bookmark Navigator**
* **Interactive Dashboard Design**

## Business Value

This dashboard simulates a real-world eCommerce reporting solution that can support:

* sales monitoring
* product performance tracking
* regional performance analysis
* payment trend analysis
* executive reporting and stakeholder presentations

## Project Files

Suggested repository structure:

```text
ecommerce-dashboard/
│── README.md
│── eCommerce.pbix
│── ecommerce\_data.csv
│── Country Flags.csv
│── Product Images.csv
│── map\_json\_countries.json
│── assets/
│   ├── dashboard-main.png
│   ├── dashboard-toggle-view.png
│   ├── Customers.png
│   ├── Orders.png
│   ├── Sales.png
│   └── Icon.png
```

## How to Use

1. Download or clone this repository.
2. Open `eCommerce.pbix` in Power BI Desktop.
3. Load the included CSV/JSON/image resources if Power BI asks to reconnect paths.
4. Interact with slicers, visuals, and bookmark buttons to explore the dashboard.

## 

## Notes

* This project is intended for portfolio, learning, and business intelligence showcase purposes.
* If image or file paths break after cloning, reconnect the local assets inside Power BI Desktop.

