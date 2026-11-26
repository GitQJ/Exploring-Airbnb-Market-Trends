# Exploring-Airbnb-Market-Trends
Applied data importing, cleaning and manipulation skills to explore New York City Airbnb data

## NYC Airbnb Market Analysis: Merging CSV, TSV & Excel Data to Profile Private Rooms | Python, pandas

Combined three Airbnb data files in different formats (CSV, TSV and Excel) into one clean dataset, then answered four questions for a real estate start-up about New York's 2019 short-term rental market. The answer: 11,356 private-room listings at an average of $141.78 a night.

# CONTEXT
A consultant scenario: a real estate start-up wanted insight on private rooms in the New York Airbnb market. The raw data was split across three files with inconsistent formats in prices, room types and dates.

# MY ROLE
I handled the loading, cleaning, merging and analysis.

# WHAT I DID
• Loaded a CSV (prices and locations), an Excel file (room types and descriptions) and a TSV (hosts and review dates) with the right pandas readers
• Merged all three on listing ID (25209 entries after merge)
• Converted review dates to datetime and found the first and last review: 2019-01-01 and 2019-07-09
• Standardised room type text to lowercase and counted private rooms: 11,356
• Stripped the " dollars" suffix from prices, converted them to numbers and computed the mean: $141.78
• Combined the four answers into a one-row summary DataFrame with the required column order

# RESULTS
• Review window: 1 January to 9 July 2019
• 11,356 private-room listings (45% of data)
• Average nightly price across all listings: $141.78
• 22053 room type spellings merged into 3 categories in lower case

# TECH STACK
Python, pandas, NumPy, Excel, CSV and TSV parsing, datetime handling, string cleaning
