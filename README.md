# Cleaning the order table:
- Removing duplicates and removing duplicates based on specific columns
- Standardizing dates, names, categories, amounts, and email addresses to a single format
- Parsing phone numbers
- Removing extra spaces at the beginning, end, and middle of lines

## Initial Data:
Synthetic dataset: https://github.com/NojoudCodes/Dirty-Data-Practice-Customer-Orders

## Tools used:
- Pandas 3.0.3
- Excel 2024

## Known Limitations:
- Due to the synthetic nature of the data, gaps were intentionally left in the Email (12), Phone (3), and OrderAmount (30) columns to avoid skewing the statistics.
- Phone numbers were generated randomly; therefore, ClearedPhone reflects standardization rather than verification of the numbers, with preference given to the region already specified in Phone.
