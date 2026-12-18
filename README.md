# Amazon Phone Search Analysis

This is my final project for the Data Analysis Diploma at AMIT . Data was given to me by the instructor . I analyzed what Amazon shows when you search for "phone": prices, ratings, Prime, delivery time, and sales.

Tools I used: Power Query, Python (pandas), Power BI, Excel.

# Dashboard
<img width="1148" height="663" alt="Screenshot 2026-11-25 020423" src="https://github.com/user-attachments/assets/ebc97440-d81a-4844-a8c6-14cbb493999c" />

<img width="1229" height="701" alt="Screenshot 2026-12-18 232230" src="https://github.com/user-attachments/assets/662d7fe0-3109-4c46-ba4f-41a199a4c705" />

# About the data
- Each row is one product shown in the search results.
- The data was given to us by the course instructor.
- After cleaning I had 289 rows and 17 columns, with no duplicates.

# What I did
1. Cleaned the data in Power Query (fixed data types, removed duplicates and HTML symbols).
2. Used Python to label each product by type (smartphone, landline, accessory) and by brand, based on words in the title.
3. Built a Power BI dashboard with filters for product type, brand and Prime.
4. Made a presentation with my findings and recommendations.

# What I found
- Most of the market is smartphones.
- Samsung has the most products (84) and the highest total sales. This is because it has more products, not because each one sells more.
- OnePlus has the highest average price (about $435). TCL has the lowest (about $41).
- Ratings are almost the same across brands (around 4.0 to 4.2).
- Price and rating are not clearly related. Cheap and expensive phones can both be rated high.
- Prime products are cheaper on average ($151 vs $254), but they take longer to arrive (5.4 days vs 3.6 days). I did not expect this, and the data does not explain why.

# Limits of this project
- Sales numbers are approximate. Amazon only shows labels like "500+".
- Brand and product type come from the title, so a few products may be labeled wrong.
- It is one search on one day, so it may not represent the whole market.

# Files
- `Final-Project_.xlsx`: the final cleaned data
- `untitled11.py`: my Python code
- `Phone_data.pbix`: the Power BI dashboard
- `Amazon_Phone_Analysis.pptx`: my presentation

# What I learned
- I learned how to combine between two tools in one cleaning workflow(Python & PowerQuery)
- How to work on a projects in this type of data

# By
Abdel Aziz Emad, Business Information Systems student at Cairo University (Georgia program).  
