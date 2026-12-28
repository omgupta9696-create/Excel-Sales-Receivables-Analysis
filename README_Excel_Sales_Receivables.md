# Excel Data Analysis Project: Sales & Receivables 📊

## Project Overview

This project uses **Microsoft Excel** to analyze sales invoices and customer receivables for an electronics business. It explores sales performance across regions, products, and parties, while also tracking payments, outstanding balances, and overdue invoices.

The workbook contains 200 invoice records dated from April to December 2026. It uses Excel formulas, Pivot Tables, slicers, charts, and conditional formatting to turn invoice-level data into useful business information.

## Project Objectives

- Calculate invoice amounts, GST, and total invoice values.
- Calculate invoice due dates using a 30-day payment period.
- Identify pending and overdue invoices.
- Analyze sales by region, product, party, and month.
- Track outstanding amounts and collection performance.
- Build Pivot Table summaries and interactive visual reports.

## Tools and Excel Features Used

- **Microsoft Excel**
- Excel formulas and date calculations
- Pivot Tables
- Slicers
- Charts
- Conditional Formatting
- Data summarization and reporting

## Workbook Structure

The Excel workbook (`Project.xlsx`) contains five sheets:

| Sheet | Purpose |
|---|---|
| `Read Me` | Project instructions and calculation requirements |
| `Questions` | 12 business questions and their answers |
| `Pivot Table` | Sales summaries by region, product, party, month, and payment status |
| `Charts` | Visual summaries of sales performance |
| `Data` | Invoice-level source data and calculated fields |

## Dataset Description

The `Data` sheet contains 200 invoice records. The main fields include:

| Column | Description |
|---|---|
| Invoice No | Unique invoice number |
| Invoice Date | Date when the invoice was created |
| Party | Customer or business name |
| Region | Customer's region |
| Product | Product sold |
| Qty | Quantity sold |
| Rate | Price per unit |
| Amount | Quantity multiplied by rate |
| GST 18% | GST calculated at 18% |
| Total | Amount including GST |
| Due Date | Invoice date plus 30 days |
| Status | Payment status: Paid or Pending |
| Month | First day of the invoice month, used for monthly summaries |
| Days Overdue | Number of overdue days for pending invoices |
| Report Date | Date used to calculate overdue days |

## Data Preparation and Calculations

The workbook instructions ask for the following calculated fields:

- **Amount (Column H):** `Qty × Rate`
- **GST 18% (Column I):** `Amount × 18%`
- **Total (Column J):** `Amount + GST`
- **Due Date (Column K):** `Invoice Date + 30 days`
- **Month (Column M):** First date of the invoice month
- **Days Overdue (Column N):** If the invoice is Pending and the due date has passed, calculate the number of overdue days; otherwise return 0.

The report date is maintained in cell `P2` of the `Data` sheet.

## Business Questions Answered

The `Questions` sheet contains 12 questions:

1. What is the total sales amount, including GST?
2. How many invoices are there?
3. What are the total sales in the Kanpur region?
4. How many Pending invoices does Sharma Traders have?
5. What is the total outstanding amount from Pending invoices?
6. What is the collection percentage?
7. What is the highest invoice amount?
8. What is the invoice number of the highest-value invoice?
9. What is the average quantity of Laptop units per invoice?
10. What is the sales growth percentage from October to November?
11. How many invoices have a total value greater than ₹2 lakh?
12. What is the total overdue amount?

## Key Results

The answers recorded in the workbook are:

| Metric | Result |
|---|---:|
| Total sales including GST | ₹1,64,48,079 |
| Total invoices | 200 |
| Kanpur region sales | ₹35,60,355 |
| Pending invoices for Sharma Traders | 11 |
| Total outstanding (Pending) | ₹51,66,571 |
| Collection percentage | 68.59% |
| Highest invoice amount | ₹4,48,400 |
| Highest-value invoice number | INV-1021 |
| Average Laptop quantity per invoice | 5.86 |
| Sales growth from October to November | 47.76% |
| Invoices above ₹2 lakh | 29 |
| Total overdue amount | ₹47,11,799 |

These values are transcribed from the workbook's `Questions` sheet.

## Pivot Tables and Charts

The workbook includes Pivot Table summaries to examine:

- Product sales across regions.
- Product sales by party.
- Region-wise monthly sales.
- Product sales by payment status.

The `Charts` sheet contains four charts:

1. Region-wise Product Sales
2. Month-wise Region Sales
3. Party-wise Product Sales
4. Status-wise Product Sales

The Pivot Table sheet also provides summarized views that can be used to compare performance across categories.

## How to Use the Project

1. Download `Project.xlsx` from this repository.
2. Open the workbook in Microsoft Excel.
3. Start with the `Read Me` sheet to understand the project instructions.
4. Review the invoice-level records in the `Data` sheet.
5. Explore the 12 business questions and answers in the `Questions` sheet.
6. Use the `Pivot Table` sheet to compare sales across regions, products, parties, and months.
7. Open the `Charts` sheet to view the sales visualizations.
8. If the workbook's formulas or Pivot Tables need refreshing after data changes, use Excel's calculation and **Refresh All** options.

## Skills Demonstrated

- Microsoft Excel
- Data cleaning and preparation
- Excel formulas
- Date calculations
- Sales and receivables analysis
- Outstanding and overdue payment tracking
- Pivot Table analysis
- Data visualization
- Conditional formatting
- Business reporting and insight generation

## Conclusion

This project demonstrates how Microsoft Excel can be used to analyze sales and receivables data. It combines invoice calculations, payment tracking, Pivot Tables, and charts to help understand sales performance and identify outstanding and overdue payments.

## Author

**Om Gupta**

PGDM | Aspiring Data Analyst

- GitHub: Add your GitHub profile link
- LinkedIn: Add your LinkedIn profile link
