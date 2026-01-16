Data Cleaning Using Power Query

Tools Used
.Microsoft Excel
.Power Query Editor

Data Cleaning Steps
1. Change Date-Time Format to Date (Order Date)
Converted the Order Date column from Date-Time format to Date format.
This helps in accurate date-based analysis and reporting.

2. Change Date-Time Format to Date (Ship Date)
Converted the Ship Date column from Date-Time format to Date format.
Improves consistency and readability of shipping data.

3. Replace Null Values in Postal Code
Replaced null values in the Postal Code column with 0.
Ensures there are no missing values in the dataset.

4. Remove Negative Values in Profit Column
Some values in the Profit column were negative.
Used the ABS (Absolute Value) function to convert negative values into positive.
This step ensures profit values are non-negative.

5. Add Remarks Column for Profit and Loss
Added a new column named Remarks.
Logic applied:
Profit → If profit value is greater than 0
Loss → If profit value is 0 or originally negative
Helps in easily identifying profit and loss records.
