# SQL Interview Questions

SQL questions from data and analytics interviews: joins, aggregation, window functions and turning a business question into a query.

**24 questions.** Each has a short answer here; the full page on Prepin has longer sample answers and what the interviewer is checking. Browse them all on [SQL Interview Questions](https://prepin.ai/questions/topic/sql/).

Practice them out loud with a free AI interviewer: [prepin.ai/ai-mock-interview](https://prepin.ai/ai-mock-interview/)

---

### Compute Examination Results

To compute examination results in SQL, use aggregate functions such as AVG for average scores, MAX for the highest score, and MIN for the lowest score. Apply WHERE clauses to filter results, like finding students who scored above a certain threshold. These techniques help efficiently analyze and summarize test score data.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/compute-examination-results-sql/)

### Create SQL code to generate the Fibonacci series

Use a recursive common table expression. Start with one row that holds the first two Fibonacci numbers, 0 and 1. Each new row takes the second number as its value and the sum of both as the next. Stop at a row number. This works in PostgreSQL, MySQL 8, SQLite and, without the word RECURSIVE, SQL Server.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sql-fibonacci-series-code/)

<sub>Company: Google, Microsoft · Topic: sql</sub>

### Deceptive Transactions

To identify deceptive transactions, I would clarify the definition of fraud, then write a SQL query filtering by the IsFraud flag or by amount thresholds. I would select relevant columns like TransactionID, AccountID, Amount, and TransactionTime for clarity. Ensuring clear, maintainable SQL is key.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/deceptive-transactions-sql/)

### Duolingo Rankings

To build a Duolingo leaderboard in SQL, join the users and activities tables on user ID, sum each user's points, group by username, and order by total points descending. Add a LIMIT clause to display only the top users if required. This method efficiently ranks users based on their accumulated points.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/duolingo-sql-rankings/)

### Eliminate Duplicate Emails

To eliminate duplicate emails, use a SQL DELETE JOIN to remove rows with the same email but higher id, keeping only the lowest id per email. If DELETE JOIN is unsupported, create a new table with unique emails, drop the old table, and rename the new one. Always use transactions for data safety.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/eliminate-duplicate-emails-sql/)

### Highest Paid Employees

To identify the highest-paid employees, use a SQL SELECT statement on the employees table, order the results by salary in descending order, and apply a LIMIT clause to specify how many top earners to retrieve. This approach ensures you get the employees with the highest salaries efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/highest-paid-sql-employees/)

### Instagram Engagements

To solve Instagram engagement SQL questions, analyze the schema and use queries with SELECT, JOIN, GROUP BY, ORDER BY, and LIMIT to retrieve metrics like top liked posts or total user likes. Efficiently structuring queries ensures accurate and fast results for engagement analysis.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/instagram-engagement-sql/)

### Latest Transaction

For the single latest transaction, sort by time in descending order, add the ID as a tie-breaker and take one row. For the latest one per account or per day, number the rows with ROW_NUMBER inside each group and keep number 1. Do not use GROUP BY with MAX alone: it gives the time, not the rest of the row.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/latest-transaction-sql-interview-question/)

### Monitoring Temperature by the EPA

I would write SQL queries using aggregate functions like AVG or MAX to analyze temperature trends by region and time period. To detect sharp changes, I would use window functions such as LAG to compare daily readings. Efficient filtering and indexing are key for handling large environmental datasets.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/monitoring-temperature-epa/)

### Netflix Category Ratings

To find the average rating for each Netflix genre, use a group by query on the genre column and calculate the average of the rating column. For example, select genre and average rating from the Netflix table and group by genre. This approach efficiently summarizes ratings by category and highlights top-performing genres.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/netflix-category-ratings-sql/)

### Online retail (2 of 5)

To retrieve all products in stock, use a select statement on the products table filtering where stock is greater than zero. For identifying top customers by purchases, group orders by customer ID, count the orders, sort in descending order, and limit the results. Both queries demonstrate key SQL skills for e-commerce data analysis.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-retail-sql-interview-questions/)

### Online shopping (1 of 5)

To solve E-commerce SQL problems, use joins to combine tables like products, orders, and sales, and aggregate functions to analyze data such as sales totals or product popularity. Efficient queries often require grouping, filtering, and sometimes subqueries to extract actionable insights from the data.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-shopping-sql-interview/)

### Online shopping (3 out of 5)

To solve E-commerce SQL problems, I first identify the relevant tables and relationships, like users, products, and orders. I use joins to combine data and apply filters for specific queries, such as retrieving a user's purchase history or calculating average order values. Proper indexing and normalization ensure efficient queries and data integrity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-shopping-sql-interview-question-1/)

### Online shopping (4 out of 5)

To identify the top 5 best-selling products, use a SQL query that sums sales by product and sorts them in descending order, then limits the result to 5. For customer purchase counts, join the Customers and Orders tables, group by customer, and count orders per customer. Both queries efficiently extract key business insights.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-shopping-sql-interview-question-2/)

### Online shopping (5 out of 5)

Use SQL aggregate functions like COUNT and SUM with GROUP BY to analyze e-commerce data, such as identifying top-selling products or calculating daily revenue. Sorting results with ORDER BY helps extract actionable insights. This approach demonstrates strong SQL skills and an understanding of key e-commerce metrics.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/online-shopping-sql-interview-question/)

### Overall Transaction Volume

To calculate overall transaction volume in SQL, use the SUM function on the transaction volume column from the relevant table. If you need the total for a specific period, add a WHERE clause to filter by date. This approach efficiently aggregates all transaction values for accurate reporting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/overall-transaction-volume-sql/)

### Project Financial Plans

To address project financial plans in SQL, I would analyze the schema, clarify requirements, and write queries using SELECT, WHERE, GROUP BY, and JOIN as needed. For example, to find projects over a certain budget, I'd filter on the Budget column. If needed, I'd join with related tables for deeper insights.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/project-financial-plans-sql/)

### Ranking Variations in Salaries

To solve this, first calculate the median salary from the data. Then, for each employee, find the absolute difference between their salary and the median. Use a ranking function like RANK to assign ranks, with smaller deviations receiving higher ranks. This method ensures objective comparison of salary differences.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/ranking-variations-salaries-sql/)

### Requests for Lyft Rides

To analyze Lyft ride requests, use SQL queries with SELECT, COUNT, GROUP BY, and ORDER BY to aggregate data by timeframe or destination. Understanding the table structure and using clear, efficient queries are key to extracting insights such as total rides, most popular destinations, or peak request times.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lyft-ride-requests-sql/)

### Sampling for Surveys

To sample data for surveys in SQL, use ORDER BY RAND() with LIMIT to select a random subset, or TABLESAMPLE if your database supports it. Sampling is useful for analyzing large datasets efficiently and can be random or stratified depending on the use case. Always ensure your sample is representative.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sampling-for-surveys-sql/)

### Staff Structure

To represent hierarchical staff structures in SQL, use a self-join on the employee table where the manager ID references the employee ID. This allows you to retrieve relationships between employees and their managers or direct reports. Recursive queries can also be used for deeper hierarchies.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/staff-structure-sql/)

### Verify Bitcoin Transactions

To verify a Bitcoin transaction using SQL, query the database to check if the transaction's inputs reference unspent outputs and confirm the transaction signature's validity. This typically involves joining the transactions, inputs, and outputs tables and filtering for unspent outputs and valid signatures. This ensures the transaction is legitimate and not a double spend.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/verify-bitcoin-transactions-sql/)

### Video Game Pairing System

To create a fair video game pairing system, use an SQL self-join on the players table, matching on similar rank or score and filtering by availability. Adjust the criteria, such as score range or location, to balance fairness with matchmaking speed. This method works well for moderate-sized datasets.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/video-game-pairing-system-sql/)

### Viewing Duration of TV Shows

To find the total viewing time for each TV show, aggregate the TimeSpent column by ShowId using a group by query. For example, select ShowId and sum TimeSpent from WatchTime grouped by ShowId. This approach is efficient and directly answers the question if total watch time per show is required.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/viewing-duration-tv-shows-sql/)
