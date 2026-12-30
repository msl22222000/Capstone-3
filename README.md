# Capstone 3: EmporiUm Northeast Region Sales Analysis

A Power BI report on four years of in-store sales (January 2022 to December 2025) for EmporiUm's Northeast region: Maryland, Massachusetts, New Jersey and Maine.

**Author:** Mohammed Sohaib Lalmi

**Program:** Year Up United Data Analytics Training Academy

**Video:** [Watch my 10-minute project video](PASTE-YOUR-VIDEO-LINK-HERE)

## The Question

How are the Northeast stores selling? The report shows how sales changed over time, what sells the most, how each state is doing, and which books are the most popular.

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

## What I Found

### Sales over time
The stores sold **$24.2M** in four years.

| Year | Total sales | Change |
|---|---|---|
| 2022 | $4.4M | |
| 2023 | $5.8M | +32% |
| 2024 | $5.9M | almost the same |
| 2025 | $8.1M | **+38%** |

The best month was **October 2025**, with about $981K.

### Sales by category

| Category | Total sales | Share |
|---|---|---|
| Technology & Accessories | $16.9M | 70% |
| Textbooks | $4.3M | 18% |
| Apparel and Merchandise | $1.1M | 4% |
| Art Supplies | $0.9M | 4% |
| Books (General) | $0.7M | 3% |
| Stationery and Supplies | $0.4M | 2% |

The region depends a lot on technology. If technology sales go down, total sales go down too.

### Sales by state

| State | Stores | Total sales | Share |
|---|---|---|---|
| Maryland | 9 | $11.5M | 47% |
| Massachusetts | 18 | $5.7M | 24% |
| New Jersey | 16 | $5.2M | 21% |
| Maine | 6 | $1.9M | 8% |

Maryland sells the most with only 9 stores. Massachusetts has twice as many stores, but sells half as much.

### Top-selling books

| # | Book | Author | Total sales |
|---|---|---|---|
| 1 | Harry Potter and the Sorcerer's Stone | J.K. Rowling | $12,493 |
| 2 | Black Holes and Baby Universes | Stephen Hawking | $10,343 |
| 3 | The Art of War | Sun Tzu | $10,138 |
| 4 | A Brief History of Time | Stephen Hawking | $10,025 |
| 5 | Of Mice and Men | John Steinbeck | $9,785 |

Stephen Hawking is the top author, because he has two books in the top five. Textbooks, study guides and reference books are not included.

## Recommendations

1. **Order more technology before October.** Technology is 70% of sales, and October 2025 was the best month.
2. **Look at opening more stores in Maine.** It has only 6 stores, but each one sells about $313K, close to a store in Massachusetts or New Jersey. Check the cost and the number of students first.
3. **Find out why Maryland sells so much.** It makes 47% of sales with only 9 of the 49 stores. Other states could learn from it.
4. **Grow the smaller categories.** Most of the money comes from technology, so growing textbooks and apparel would lower the risk.
5. **Give the top 10 books their own display.** General books are only 3% of sales, so there is room to grow.

## Files

| File | Description |
|---|---|
| `Lalmi_capstone3.pbix` | Power BI report |
| `Capstone3_Sample_Sales.xlsx` | Sales data |
| `book list.txt` | Book titles and authors |
