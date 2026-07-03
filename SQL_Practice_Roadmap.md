# SQL Practice Roadmap — Zero to Hero
### Curated from LeetCode's "SQL 50" study plan and HackerRank's SQL track

Work top to bottom, in order — each stage maps to a section of your class notes, and later problems assume earlier ones are solid.

**A transparency note on the links below:** HackerRank challenge URLs often don't match the problem's visible title (for example, "Population Census" is actually hosted at `/challenges/asian-population/`), so I verified every HackerRank link below by pulling HackerRank's own category pages directly rather than guessing. A handful of problems further down HackerRank's list (mostly higher-numbered Weather Observation Station challenges) weren't visible in what loaded, since the site paginates via JavaScript — those are marked with a link straight to the filtered category page instead, where the exact title can be found in a few seconds. LeetCode links use its standard `leetcode.com/problems/<slug>/` pattern, which is stable and predictable, so those are direct links throughout.

---

## Stage 0 — Absolute basics: SELECT, WHERE, ORDER BY

**HackerRank — Basic Select**
- [Select All](https://www.hackerrank.com/challenges/select-all-sql/problem)
- [Select By ID](https://www.hackerrank.com/challenges/select-by-id/problem)
- [Japanese Cities' Attributes](https://www.hackerrank.com/challenges/japanese-cities-attributes/problem)
- [Japanese Cities' Names](https://www.hackerrank.com/challenges/japanese-cities-name/problem)
- [Revising the Select Query I](https://www.hackerrank.com/challenges/revising-the-select-query/problem)
- [Revising the Select Query II](https://www.hackerrank.com/challenges/revising-the-select-query-2/problem)
- [Weather Observation Station 1](https://www.hackerrank.com/challenges/weather-observation-station-1/problem)
- [Weather Observation Station 3](https://www.hackerrank.com/challenges/weather-observation-station-3/problem)
- [Weather Observation Station 4](https://www.hackerrank.com/challenges/weather-observation-station-4/problem)
- More Basic Select problems (Higher Than 75 Marks, Employee Names, Employee Salaries): [browse the filtered category here](https://www.hackerrank.com/domains/sql?filters%5Bsubdomains%5D%5B%5D=select)

**LeetCode — Easy**
- [595. Big Countries](https://leetcode.com/problems/big-countries/)
- [584. Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)
- [1757. Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)
- [1148. Article Views I](https://leetcode.com/problems/article-views-i/)
- [1683. Invalid Tweets](https://leetcode.com/problems/invalid-tweets/)
- [1527. Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/)
- [183. Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/)

**Checkpoint:** if you can comfortably write a WHERE clause with AND/OR/NOT and explain in one sentence why it filtered the rows it did, move on.

---

## Stage 1 — LIKE, IN, BETWEEN, pattern matching

**HackerRank — Basic/Advanced Select**
- [Weather Observation Station 5](https://www.hackerrank.com/challenges/weather-observation-station-5/problem)
- [The PADS](https://www.hackerrank.com/challenges/the-pads/problem)
- More Weather Observation Station variants (6–9): [browse the filtered category here](https://www.hackerrank.com/domains/sql?filters%5Bsubdomains%5D%5B%5D=select)

**LeetCode — Easy**
- [1873. Calculate Special Bonus](https://leetcode.com/problems/calculate-special-bonus/)
- [1517. Find Users With Valid E-Mails](https://leetcode.com/problems/find-users-with-valid-e-mails/)
- [1667. Fix Names in a Table](https://leetcode.com/problems/fix-names-in-a-table/)

---

## Stage 2 — DISTINCT, aggregate functions (COUNT, SUM, AVG, MIN, MAX)

**HackerRank — Aggregation**
- [Revising Aggregations - The Count Function](https://www.hackerrank.com/challenges/revising-aggregations-the-count-function/problem)
- [Revising Aggregations - The Sum Function](https://www.hackerrank.com/challenges/revising-aggregations-sum/problem)
- [Revising Aggregations - Averages](https://www.hackerrank.com/challenges/revising-aggregations-the-average-function/problem)
- [Average Population](https://www.hackerrank.com/challenges/average-population/problem)
- [Japan Population](https://www.hackerrank.com/challenges/japan-population/problem)
- [Population Density Difference](https://www.hackerrank.com/challenges/population-density-difference/problem)
- [Weather Observation Station 2](https://www.hackerrank.com/challenges/weather-observation-station-2/problem)
- [Weather Observation Station 13](https://www.hackerrank.com/challenges/weather-observation-station-13/problem)

**LeetCode — Easy**
- [620. Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)
- [1141. User Activity for the Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/)
- [511. Game Play Analysis I](https://leetcode.com/problems/game-play-analysis-i/)

**Checkpoint:** you should be able to explain, without looking it up, why an aggregate function always collapses to one row unless GROUP BY is involved.

---

## Stage 3 — GROUP BY and HAVING (the stage most students need extra reps on)

**HackerRank — Aggregation**
- [The Blunder](https://www.hackerrank.com/challenges/the-blunder/problem)
- [Top Earners](https://www.hackerrank.com/challenges/earnings-of-employees/problem)
- More GROUP BY-heavy problems (Weather Observation Station 14–20, Population Census family): [browse the filtered category here](https://www.hackerrank.com/domains/sql?filters%5Bsubdomains%5D%5B%5D=aggregation)

**LeetCode — Easy**
- [1050. Actors and Directors Who Cooperated At Least Three Times](https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times/)
- [586. Customer Placing the Largest Number of Orders](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/)
- [1729. Find Followers Count](https://leetcode.com/problems/find-followers-count/)
- [1731. The Number of Employees Which Report to Each Employee](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/)
- [1741. Find Total Time Spent by Each Employee](https://leetcode.com/problems/find-total-time-spent-by-each-employee/)
- [596. Classes More Than 5 Students](https://leetcode.com/problems/classes-more-than-5-students/)

**LeetCode — Medium**
- [619. Biggest Single Number](https://leetcode.com/problems/biggest-single-number/)
- [1789. Primary Department for Each Employee](https://leetcode.com/problems/primary-department-for-each-employee/)

**Checkpoint (write this out before moving to JOINs):** in your own words, what's the difference between DISTINCT and GROUP BY, and why does HAVING exist instead of just using WHERE? If you can't answer this cleanly, re-read Section 11 of your notes before continuing.

---

## Stage 4 — JOINs (start with 2-table, work up to multi-table)

**HackerRank — Basic Join** *(all verified directly against HackerRank — note several titles don't match their URLs)*
- [Population Census](https://www.hackerrank.com/challenges/asian-population/problem)
- [African Cities](https://www.hackerrank.com/challenges/african-cities/problem)
- [Average Population of Each Continent](https://www.hackerrank.com/challenges/average-population-of-each-continent/problem)
- [The Report](https://www.hackerrank.com/challenges/the-report/problem)
- [Top Competitors](https://www.hackerrank.com/challenges/full-score/problem)
- [Ollivander's Inventory](https://www.hackerrank.com/challenges/harry-potter-and-wands/problem)
- [Challenges](https://www.hackerrank.com/challenges/challenges/problem)
- [Contest Leaderboard](https://www.hackerrank.com/challenges/contest-leaderboard/problem)
- More Basic/Advanced Join problems (SQL Project Planning, Placements, Symmetric Pairs): [browse the filtered Basic Join category](https://www.hackerrank.com/domains/sql?filters%5Bsubdomains%5D%5B%5D=join)

**HackerRank — Advanced Select/Join** *(self-joins and tree-structured joins)*
- [Occupations](https://www.hackerrank.com/challenges/occupations/problem)
- [Binary Tree Nodes](https://www.hackerrank.com/challenges/binary-search-tree-1/problem)
- [New Companies](https://www.hackerrank.com/challenges/the-company/problem)

**LeetCode — Easy (two-table joins)**
- [175. Combine Two Tables](https://leetcode.com/problems/combine-two-tables/)
- [181. Employees Earning More Than Their Managers](https://leetcode.com/problems/employees-earning-more-than-their-managers/)
- [182. Duplicate Emails](https://leetcode.com/problems/duplicate-emails/)
- [1378. Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/)
- [1068. Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/)
- [577. Employee Bonus](https://leetcode.com/problems/employee-bonus/)
- [1587. Bank Account Summary II](https://leetcode.com/problems/bank-account-summary-ii/)
- [1084. Sales Analysis III](https://leetcode.com/problems/sales-analysis-iii/)

**LeetCode — Easy/Medium (self-joins — these look different from every join before them, worth doing as a deliberate group)**
- [197. Rising Temperature](https://leetcode.com/problems/rising-temperature/)
- [1661. Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/)
- [1581. Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)
- [1978. Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/)

**LeetCode — Medium (multi-table joins, the real payoff level)**
- [1280. Students and Examinations](https://leetcode.com/problems/students-and-examinations/)
- [570. Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/)
- [1934. Confirmation Rate](https://leetcode.com/problems/confirmation-rate/)

**Checkpoint:** attempt 1280 (Students and Examinations) without hints first — it's the closest LeetCode equivalent to the four-table Customers→Orders→OrderDetails→Products query from class.

---

## Stage 5 — Subqueries (the natural next step after JOINs)

Not covered in class yet — a subquery nests one query inside another, often used when a JOIN would be awkward or you need to compare a row against a computed value.

**LeetCode — Easy**
- [1350. Students With Invalid Departments](https://leetcode.com/problems/students-with-invalid-departments/)
- [1327. List the Products Ordered in a Period](https://leetcode.com/problems/list-the-products-ordered-in-a-period/)

**LeetCode — Medium**
- [1341. Movie Rating](https://leetcode.com/problems/movie-rating/)
- [1633. Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/)
- [1613. Find the Missing IDs](https://leetcode.com/problems/find-the-missing-ids/)

---

## Stage 6 — Hero tier: window functions, CTEs, advanced string/date functions

Genuinely beyond an easy-to-medium beginner path — flagged so ambitious students know where to go next, not to assign this week.

- LeetCode's [Advanced SQL 50 study plan](https://leetcode.com/studyplan/premium-sql-50/) — window functions (RANK, ROW_NUMBER, LAG/LEAD), CTEs, pivoting. Requires LeetCode Premium.
- HackerRank's [SQL (Advanced) skills track](https://www.hackerrank.com/domains/sql) — filter by "SQL (Advanced)" under Skills — covers CTEs, window functions, and date/quarter aggregation.
- Concepts to learn before attempting this tier: `RANK()` / `DENSE_RANK()` / `ROW_NUMBER()`, `WITH` (Common Table Expressions), `LAG()`/`LEAD()`, `CASE WHEN` for pivoting rows into columns.

---

## Suggested weekly pace for a full class

| Week | Stage | Problem count target |
|---|---|---|
| 1 | Stage 0 + 1 | 10–12 problems |
| 2 | Stage 2 | 8–10 problems |
| 3 | Stage 3 | 10–12 problems (the slow week — budget extra time) |
| 4 | Stage 4 | 12–15 problems |
| 5 | Stage 5 | 6–8 problems |
| 6+ | Stage 6 | self-paced, optional |

**One rule worth enforcing:** no student should attempt Stage 4 (JOINs) until they can pass the Stage 3 checkpoint question out loud, unprompted.
