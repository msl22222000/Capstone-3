# Capstone 3: EmporiUm Northeast Region Sales Analysis

A Power BI report on four years of in-store sales (January 2022 to December 2025) for EmporiUm's Northeast region: Maryland, Massachusetts, New Jersey and Maine.

**Author:** Mohammed Sohaib Lalmi

**Program:** Year Up United Data Analytics Training Academy

**Video:** [Watch my 10-minute project video](PASTE-YOUR-VIDEO-LINK-HERE)

## Tools

- Power BI Desktop
- Power Query
- DAX
- GitHub

## The Data

- **Store Sales:** 335,129 in-store sales for the whole company (182,914 in the Northeast)
- **Products:** 669 products with their categories
- **Store Locations:** 111 stores and their states (49 in the Northeast)
- **Management Team:** which states belong to each region
- **Book list:** 90 book titles and their authors

Online sales are not included, because the company assigns them to the West region.

## Approach

1. **Cleaned the data in Power Query**
   - Changed short state names (CT, ME, NY, MA) to full names
   - Removed the Category column from Store Sales, because 53,282 rows had an error, and used the category from Products
   - Kept only the state and region columns from Management Team
   - Added the book authors from the text file to Products
2. **Built the data model**
   - Connected Store Sales to Products and Store Locations
   - Connected Store Locations to State Region
   - Created a Total Sales measure with DAX
   - Filtered the report to the Northeast region
3. **Created the report**
   - **Sales Overview page:** sales by month, by category and by state, with a State filter
   - **Top Books page:** top 10 books with authors, and sales by author

## Key Findings

- The Northeast stores sold **$24.2M** in four years.
- Sales grew **38%** in 2025, from $5.9M to $8.1M.
- The best month was **October 2025**, with about $981K.
- **Technology & Accessories** is about 70% of all sales.
- **Maryland** has the most sales (47%), then Massachusetts (24%), New Jersey (21%) and Maine (8%).
- One store, **North Harford** in Maryland, is about 36% of the region's sales.
- The best-selling book is *Harry Potter and the Sorcerer's Stone* ($12,493).

## Recommendations

1. **Keep technology in stock.** It brings in most of the region's money.
2. **Check the North Harford numbers.** If they are correct, learn from what that store does.
3. **Offer bigger items to stationery buyers.** Stationery has the most sales of any category, but each one is only about $10.
4. **Keep the top 10 books easy to find in every store.**

## Files

| File | Description |
|---|---|
| `Lalmi_capstone3.pbix` | Power BI report |
| `Capstone3_Sample_Sales.xlsx` | Sales data |
| `book list.txt` | Book titles and authors |
