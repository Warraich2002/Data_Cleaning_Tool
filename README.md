# 🧹 Data Cleaning + Reporting Tool

## 📄 Overview
This project automates the process of cleaning raw sales data and generating summarized reports in Excel format. 
It groups data by region, calculates total, average, and count of sales, and exports a styled Excel report.

## ⚙️ Features
- Clean and process CSV/Excel data using **pandas**
- Generate aggregated sales summary by region
- Save results to Excel with formatting using **openpyxl**
- Ideal for automating daily or weekly business reports

## 🧰 Tech Stack
- Python 3.x
- pandas
- openpyxl

## 🚀 How to Use
1. Place your sales dataset in the project folder (e.g., `sales_data.xlsx`).
2. Run the script:
   ```bash
   python data_reporting_tool.py

3. The program will generate:

sales_report.xlsx → cleaned summary

sales_report_styled.xlsx → formatted Excel report

## 🧾 Example Output
Region	sum	mean	count
North	400	200	2
South	200	200	1
## 👨‍💻 Author

Muhammad Babar Ayyaz