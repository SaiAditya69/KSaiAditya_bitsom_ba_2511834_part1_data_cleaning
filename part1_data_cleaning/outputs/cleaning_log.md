### Duplicate Handling Summary

* **Total Records Analyzed:** 931
* **Exact Duplicate Rows Found:** 0
* **Duplicate Order IDs Found:** 61
* **Records Removed:** 0
* **Records Flagged for Review:** 61

### Duplicate Handling Logic

Duplicate records were identified using the COUNTIF function on the `order_id` column to detect repeated order IDs.

No exact duplicate rows (i.e., rows with identical values across all columns) were found in the dataset. Therefore, no records were removed using the "Remove Duplicates" feature.

However, 61 records were identified as having duplicate `order_id` values with differences in other fields such as customer details, dates, or transaction values. These records represent conflicting duplicates.

To preserve data integrity and avoid accidental data loss, these conflicting records were not deleted. Instead, they were clearly flagged using a `duplicate_flag` column for further review and analysis.

This approach ensures that potential data inconsistencies are highlighted while maintaining all original records for business validation.

### Business Rules Application Log

The dataset was cleaned and validated using the following business rules:

1. **Missing Region**
   Missing values in the region column were replaced with "Unknown" to maintain consistency. These records were flagged for data quality review.

2. **Missing Ship Mode**
   Missing ship_mode values were filled with "Unknown" and flagged accordingly.

3. **Missing Discount**
   Missing discount values were treated as 0 where other sales-related fields were valid, ensuring accurate calculation of sales and profit.

4. **Negative Discount Values**
   Records with negative discount values were flagged as "Invalid" as they violate business logic.

5. **Discount Above Allowed Range**
   Discounts greater than 50% were considered unrealistic and flagged as "Invalid".

6. **Cancelled Orders**
   Orders marked as "Cancelled" were excluded from final sales and profit analysis.

7. **Failed Payments**
   Orders with failed payment status were excluded from completed transaction summaries.

8. **Refunded Orders**
   Refunded orders were identified and flagged separately to enable independent analysis.

9. **Invalid Shipping Dates**
   Records where ship_date occurred before order_date were flagged as "Invalid" shipping records.

A consolidated **data_quality_flag** column was created to categorize each record as Clean, Warning, or Invalid based on the above rules.

This structured approach ensures high data quality, preserves critical records, and supports reliable business analysis.

# Data Cleaning Log

## 1. Issues Identified

The following data quality issues were identified in the raw dataset:

* Inconsistent text formatting (case differences, extra spaces)
* Missing values in key fields such as region, ship_mode, and discount
* Mixed date formats in order_date and ship_date columns
* Invalid date relationships (ship_date earlier than order_date)
* Duplicate order_id values with conflicting information
* Negative and unrealistic discount values
* Order status inconsistencies (Cancelled, Refunded, Failed)
* Potential inconsistencies in sales and profit calculations

---

## 2. Cleaning Actions Performed

The following cleaning steps were applied:

* Standardized text fields using TRIM and PROPER functions
* Converted date columns into consistent format (dd-mm-yyyy)
* Created shipping_delay_days column to calculate delivery time
* Identified and flagged invalid shipping records
* Created duplicate_flag column to identify duplicate order IDs
* No exact duplicate rows were found; therefore, no records were removed
* Created calculated columns such as cleaned_discount, calculated_sales, calculated_profit, and profit_margin
* Extracted order_month and order_year from order_date
* Created a data_quality_flag column to classify records

---

## 3. Business Rules Applied

The following business rules were implemented:

* Missing region and ship_mode values were replaced with "Unknown"
* Missing discount values were treated as 0 where applicable
* Negative and excessive discount values (>50%) were flagged as invalid
* Orders with ship_date earlier than order_date were flagged as invalid
* Cancelled and failed payment orders were excluded from final sales analysis
* Refunded orders were identified and marked for separate analysis

---

## 4. Assumptions Made

* Maximum valid discount threshold was assumed to be 50%
* Missing discount values were considered as 0 when other fields were valid
* Duplicate order IDs with differing data represent valid business scenarios and were not removed
* Date formats were standardized assuming day-month-year format

---

## 5. Records Removed

* Exact duplicate rows found: 0
* Records removed: 0

---

## 6. Records Flagged

* Duplicate records flagged: 61
* Records with invalid discount values were flagged
* Records with invalid shipping dates were flagged
* Records with missing critical fields were marked as warnings

---

## 7. Limitations

* Some assumptions were made due to lack of business rules documentation
* Discount threshold was assumed and may vary in real scenarios
* Data validation was limited to available fields and rules
* External validation of customer or transaction data was not performed

---

## 8. Conclusion

The dataset has been cleaned, validated, and enhanced with calculated fields and quality flags. The final dataset is structured, consistent, and ready for analysis and reporting.
