mysql> CREATE TABLE Watch_History (
    ->     user_id INT,
    ->     movie_title VARCHAR(100),
    ->     genre VARCHAR(50),
    ->     watch_date DATE
    -> );
Query OK, 0 rows affected (0.03 sec)


mysql> INSERT INTO Watch_History (user_id, movie_title, genre, watch_date) VALUES 
    -> (1, 'Inception', 'Sci-Fi', '2024-01-01'),
    -> (1, 'Inception', 'Sci-Fi', '2024-01-05'),
    -> (2, 'Interstellar', 'Sci-Fi', '2024-01-02'),
    -> (1, 'The Dark Knight', 'Action', '2024-01-06');


DAY 2 – Refining Results (DISTINCT & LIMIT)
Concept Explanation: When working with real databases, data is repetitive and massive.

DISTINCT: This keyword removes duplicate rows from your result. It ensures every row in your output is unique.

LIMIT: This tells the database to stop fetching after "N" rows. It is your safety net to prevent a "data flood."


select * from Watch_History;
+---------+-----------------+--------+------------+
| user_id | movie_title     | genre  | watch_date |
+---------+-----------------+--------+------------+
|       1 | Inception       | Sci-Fi | 2024-01-01 |
|       1 | Inception       | Sci-Fi | 2024-01-05 |
|       2 | Interstellar    | Sci-Fi | 2024-01-02 |
|       1 | The Dark Knight | Action | 2024-01-06 |
+---------+-----------------+--------+------------+


select distinct movie_title from Watch_History;
+-----------------+
| movie_title     |
+-----------------+
| Inception       |
| Interstellar    |
| The Dark Knight |
+-----------------+


select * from Watch_History limit 2;
+---------+-------------+--------+------------+
| user_id | movie_title | genre  | watch_date |
+---------+-------------+--------+------------+
|       1 | Inception   | Sci-Fi | 2024-01-01 |
|       1 | Inception   | Sci-Fi | 2024-01-05 |
+---------+-------------+--------+------------+


Learn Section (Mental Models)
Mental Model: DISTINCT is a Deduplication Filter. LIMIT is a Horizontal Cut.

Interview Insight: "How do you preview a table without hitting performance?" -> Answer: SELECT * FROM table LIMIT 10;.

Recruiter View: They check if you use LIMIT in your "Exploratory Data Analysis" scripts. It proves you understand that server resources cost money.

# Day 2: Removing Duplicates and Controlling Output

## Using DISTINCT for Unique Categorical Data

## Performance Safety with LIMIT

## The ORDER OF EXECUTION: SELECT -> FROM -> LIMIT


Easy: Write a query to find all unique platform names in the Plays table. Medium: Write a query to show the user_id and genre for only the first 3 rows of the table. Hard (The Engineer's Test): You have a table called Logs with 1 Billion rows. You run SELECT DISTINCT status FROM Logs;. There are only 2 possible statuses: 'SUCCESS' and 'FAILURE'. Why might this query still take a long time to run? (Hint: Does the database know there are only 2 types before it starts looking?)

ans 
for q1   select distinct platform from Plays;
for q2   select user_id ,genre from Plays limit 3; if we dont use comma only the last called column will be shown the genre column this ans your following question . value on the table will be of first -->user_id but the column name would be genre

for q3 the database doesnt know the there are only two possible ans and it will check whole 1 b rows 