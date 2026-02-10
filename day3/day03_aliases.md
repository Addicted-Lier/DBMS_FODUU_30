# Day 3: Aliases (AS) - Making Data Readable
## Column Aliasing for Business Logic
## The Space Constraint: Using Underscores vs Quotes
## Table Aliasing: A Preview for Joins

Learn Section (Mental Models)

Mental Model: AS is a Sticky Note. You aren't changing the name of the column in the actual database; you're just putting a sticker over it for today's result.

Interview Insight: "Can you alias a table?" Yes. FROM Orders AS o. This is huge when joining 5 tables together—it saves you from typing the full table name 100 times.

Recruiter View: They look for "Self-Documenting Code." Good aliases mean your code is easy for other developers to read.


select * from Orders;
+----------+---------------+------------+--------------+
| order_id | customer_name | item_price | delivery_fee |
+----------+---------------+------------+--------------+
|     5001 | Rahul         |        250 |           30 |
|     5002 | Simran        |        120 |           20 |
+----------+---------------+------------+--------------+


Difficulty Check
Easy: Write a query for the Orders table that renames order_id to ID. Medium: Write a query that selects item_price but gives it an alias with a space: "Unit Price". Hard: If you run SELECT customer_name AS Name FROM Orders;, and then immediately run SELECT Name FROM Orders;, will the second query work? Why or why not?

ANS
for q1 select order_id as ID from Orders;
for q2 select item_price as "Unit Price" from Orders; ""
for q3 it wont work as it doesnt change the in original table


<tutor_assessment>

Easy (Q1): Correct.
Medium (Q2): Correct. You used the double quotes correctly for the space.
Hard (Q3): Correct. You hit the nail on the head. The alias is "ephemeral" (temporary). Once the query finishes, the nickname vanishes.