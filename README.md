🧹 Data Cleaning Workflow (Pandas)


📌 Overview
This project focuses on cleaning and transforming a raw Excel dataset using pandas, while preserving the integrity of the original data.

🔹 Steps Performed

1. Imported the pandas library and loaded the Excel file using the read_excel() function.
2. Created a copy of the original DataFrame to perform all data cleaning operations, ensuring the source dataset remained unchanged.
3. The initial dataset was messy, containing several data quality issues:
    Improperly formatted phone numbers
    Duplicate records
    Multiple values embedded in the paying_subscription column
    Multiple values embedded in the do_not_contact column
    Initial shape: 21 rows × 8 columns
4. Applied systematic data cleaning steps to resolve these issues and exported the cleaned dataset.
The final cleaned dataset was reduced to 11 rows and expanded to 9 well-structured columns, with headers properly aligned.
5. Added Markdown explanations above each code block in the notebook to clearly document the purpose of every transformation for better readability and maintainability.


✅ Outcome

Clean, structured, and analysis-ready dataset
Original data preserved via DataFrame copying
Well-documented code for easy understanding and reuse

🛠️ Tools Used
- Python 3.x
- Pandas
- Jupyter Notebook
