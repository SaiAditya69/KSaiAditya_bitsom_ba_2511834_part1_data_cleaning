# Part 1: Business Data Cleaning, Validation & Excel Reporting

## 📌 Problem Summary

This project focuses on cleaning and validating a retail sales dataset containing order-level transaction data. The raw dataset contained multiple data quality issues such as inconsistent text formatting, missing values, duplicate records, invalid discounts, and incorrect date relationships.

The objective was to transform the raw dataset into a clean, structured, and analysis-ready format and generate meaningful business reports.

---

## 📊 Dataset Description

The dataset consists of **931 order records** with the following information:

* Order details: order_id, order_date, ship_date
* Customer details: customer_id, customer_name, segment
* Location details: region, state, city
* Product details: category, sub_category, product_name
* Transaction details: quantity, unit_price, discount, sales, cost, profit
* Status fields: payment_status, order_status

---

## 🛠 Tools Used

* Microsoft Excel
* Excel Functions: TRIM, IF, COUNTIF, COUNTBLANK, TEXT, YEAR
* Pivot Tables
* Data Cleaning & Validation Techniques

---

## 🧹 Cleaning Steps Performed

* Standardized text fields (removed extra spaces, fixed case issues)
* Converted date fields into consistent format
* Created **shipping_delay_days** to validate delivery timelines
* Identified duplicate order IDs using COUNTIF
* Handled missing values in region, ship_mode, and discount
* Validated discount values and flagged invalid entries
* Created calculated columns: cleaned_discount, calculated_sales, calculated_profit, profit_margin
* Extracted **order_month** and **order_year**
* Created **data_quality_flag** to classify records

---

## 📏 Business Rules Applied

* Missing region and ship_mode → filled as **"Unknown"**
* Missing discount → treated as **0 (if valid)**
* Negative or excessive discount (>50%) → flagged as **Invalid**
* Ship date before order date → flagged as **Invalid**
* Cancelled and failed payment orders → excluded from final analysis
* Refunded orders → handled separately for reporting

---

## ⚠️ Data Quality Issues Found

* **61 duplicate order IDs** identified (conflicting records)
* Missing values in region, ship_mode, and discount
* Invalid discount values (negative or too high)
* Shipping inconsistencies (negative delay)
* Presence of cancelled, refunded, and failed transactions

---

## 📊 Summary of Final Pivot Reports

The following pivot summaries were created:

* Sales and profit by region
* Sales by category and sub-category
* Order count by ship mode
* Profit margin by customer segment
* Order status (cancelled/refunded/failed) by region
* Monthly sales trend

Sorting and filtering were applied to enhance analysis clarity.

---

## 📈 Key Business Insights

* Certain regions contribute significantly higher revenue and profit
* Specific product categories dominate overall sales
* Cancelled, refunded, and failed orders impact total revenue
* Discount inconsistencies can reduce profitability
* Shipping issues highlight potential operational inefficiencies

---

## 🧠 Assumptions and Limitations

* Maximum discount threshold assumed as **50%**
* Missing discount values treated as 0 based on business assumption
* Duplicate order IDs with conflicting data were not removed
* Analysis limited to available dataset (no external validation)

---

## 🖼 Screenshots Included

The repository includes the following screenshots:

* Raw dataset preview
* Cleaned dataset with calculated columns
* Pivot summary reports

---

## ✅ Conclusion

The dataset was successfully cleaned, validated, and transformed into a structured format suitable for analysis. Data quality issues were identified and handled using defined business rules. The final outputs provide reliable insights for business decision-making.

