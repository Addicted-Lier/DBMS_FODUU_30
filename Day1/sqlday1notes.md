SELECT * FROM students;
+------------+-------+------+---------+-------+
| student_id | name  | age  | city    | marks |
+------------+-------+------+---------+-------+
|          1 | Aman  |   20 | Delhi   |    80 |
|          2 | Riya  |   21 | Mumbai  |    92 |
|          3 | Kabir |   19 | Kolkata |    67 |
|          4 | Sara  |   22 | Delhi   |    74 |
|          5 | Arjun |   20 | Mumbai  |    88 |
+------------+-------+------+---------+-------+

Practice
Easy: Write a query to fetch only the category from the Products table. Medium: Write a query to fetch name and stock_count, but rename stock_count to inventory using the AS keyword (Research AS briefly!). Hard: If a table has a column named Status and another named Date, write a query that pulls them. Then, explain what happens if you accidentally swap the order to FROM Products SELECT Status, Date;. (Does it work? Why?)


🧠 Why AS exists

AS lets us:

👉 rename columns in output
👉 make results readable
👉 match business terminology

Example:

Tech column → stock_count
Manager wants → inventory

✅ Syntax
SELECT column_name AS new_name
FROM table;

🎯 Does AS change the column name permanently?

👉 NO ❌
It changes only the output of that query.

Once the query finishes → original name remains.

FOR LAST QUESTION 
The SQL Engine follows a specific Execution Order. It needs to know where the data is (FROM) before it can decide what to pick (SELECT). If you swap them, the compiler throws a "Syntax Error" because it doesn't know what Status is until you've pointed it to the Products table.