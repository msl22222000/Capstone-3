# Capstone 3: EmporiUm Northeast Region Sales Analysis

A Power BI report on four years of in-store sales (January 2022 to December 2025) for EmporiUm's Northeast region: Maryland, Massachusetts, New Jersey and Maine.

**Author:** Mohammed Sohaib Lalmi

**Program:** Year Up United Data Analytics Training Academy

**Video:** https://yearuptemp-my.sharepoint.com/:v:/g/personal/mlalmi_my_yearupunited_org/IQCjKuIDeQ9BToR8deypXRBbAVbH3r1FChjU4v6myf9dZDI?e=HO0viB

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
   - Created two DAX measures: Total Sales and Number of Stores
   - Filtered the report to the Northeast region
3. **Created the report**
   - **Sales Overview page:** total sales, sales by month, by category and by state, with state buttons that filter the page
   - **Top Books page:** top 10 books with authors, and sales by author

## Key Findings

- The 49 Northeast stores sold **$24.2M** in four years.
- Sales were almost the same in 2023 ($5.8M) and 2024 ($5.9M).
- Sales grew **38%** in 2025, to $8.1M.
- The best month was **October 2025**, with about $981K.
- **Technology & Accessories** is about 70% of all sales ($16.9M).
- **Textbooks** are second, with about 18% ($4.3M). The other four categories are small.
- **Maryland** has the most sales (47%), with only 9 stores.
- **Massachusetts** is second (24%), even though it has the most stores (18).
- **New Jersey** has 21% of sales with 16 stores, and **Maine** has 8% with 6 stores.
- The best-selling book is *Harry Potter and the Sorcerer's Stone* by J.K. Rowling ($12,493).
- **Stephen Hawking** is the top author, with two books in the top 10.

## Recommendations

1. **Order more technology before October.** Technology is 70% of sales, and October 2025 was the best month.
2. **Look at opening more stores in Maine.** It has only 6 stores, but each one sells about $313K, close to a store in Massachusetts or New Jersey.
3. **Find out why Maryland sells so much.** It makes 47% of sales with only 9 of the 49 stores.
4. **Grow the smaller categories.** Most of the money comes from technology, so growing textbooks and apparel would lower the risk.
5. **Give the top 10 books their own display.** General books are only 3% of sales, so there is room to grow.

## Files

| File | Description |
|---|---|
| `Lalmi_capstone3.pbix` | Power BI report |
| `Capstone3_Sample_Sales.xlsx` | Sales data |
| `book list.txt` | Book titles and authors |
