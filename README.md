# Capstone 3: EmporiUm Northeast Region Sales Analysis

A Power BI report on four years of sales (January 2022 to December 2025) for EmporiUm's Northeast region: Maryland, Massachusetts, New Jersey and Maine.

**Author:** Mohammed Sohaib Lalmi

**Program:** Year Up United Data Analytics Training Academy

**Video:** [Watch my 10-minute project video](PASTE-YOUR-VIDEO-LINK-HERE)

## Tools

- Power BI Desktop
- Power Query
- DAX
- GitHub

## The Data

- **Store Sales:** 335,129 in-store sales
- **Online Sales:** 127,965 online sales
- **Products:** 669 products with their categories
- **Store Locations:** 111 stores and their states
- **Management Team:** which states belong to each region
- **Book list:** 90 book titles and their authors

## Approach

1. **Cleaned the data**
   - Used the category from the Products table, because 53,282 store sales had an error instead of a category
   - Changed short state names (CT, ME, NY, MA) to full names
   - Joined the year, month and day columns in Online Sales into one date
   - Matched the book authors to the Products table
2. **Built the data model**
   - Combined store and online sales into one Sales table
   - Connected Sales to Products, Calendar, State Region and Store Locations (star schema)
3. **Created the report**
   - **Sales Overview page:** sales by month, by category and by state
   - **Top Books page:** top 10 books with authors, and sales by author
   - A Channel filter switches between in-store and online sales

**Note:** Online orders shipped to Northeast states are included. The company assigns online sales to the West region, so use the Channel filter to see in-store sales only.

## Key Findings

- The region sold **$33.0M** in four years: $24.2M in stores and $8.8M online.
- Sales grew **71%** in 2025, from $7.5M to $12.8M. Online sales almost tripled.
- **Technology & Accessories** is 68% of all sales.
- **Maryland** has the most sales over four years (39%), but **Massachusetts** passed it in 2025.
- One store, **North Harford** in Maryland, is 26% of the region's sales.
- The best-selling book is *Harry Potter and the Sorcerer's Stone*.

## Recommendations

1. **Stock up on technology before October.** The best month each year since 2023 was between October and December.
2. **Copy what works online in Massachusetts.** Online orders there grew more than four times in 2025.
3. **Check the North Harford numbers.** If they are correct, learn from what that store does.
4. **Offer bigger items to stationery buyers.** Stationery has the most sales of any category, but each one is only about $13.

## Files

| File | Description |
|---|---|
| `Lalmi_capstone3.pbix` | Power BI report |
| `Capstone3_Sample_Sales.xlsx` | Sales data |
| `book list.txt` | Book titles and authors |
