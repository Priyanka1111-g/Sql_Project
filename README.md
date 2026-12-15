# Sql_Project

CREATE TABLE EmployeeActions (
    emp_id INT,
    action VARCHAR(50),
    action_time DATETIME
);

INSERT INTO EmployeeActions (emp_id, action, action_time)
VALUES
(1, 'login',  '2025-10-14 09:00:00'),
(1, 'browse', '2025-10-14 09:20:00'),
(1, 'logout', '2025-10-14 10:00:00'),
(2, 'login',  '2025-10-14 09:10:00'),
(2, 'logout', '2025-10-14 09:30:00');

WITH ActionDiff AS (
    SELECT
        emp_id,
        action_time,
        LAG(action_time) OVER (
            PARTITION BY emp_id
            ORDER BY action_time
        ) AS previous_time
    FROM EmployeeActions
)
SELECT
    emp_id,
    ROUND(
        AVG(TIMESTAMPDIFF(SECOND, previous_time, action_time)) / 60,
        2
    ) AS avg_time_difference_minutes
FROM ActionDiff
WHERE previous_time IS NOT NULL
GROUP BY emp_id;

output:
emp_id  avg_time_difference_minutes
2 20.00
1 30.00

In mu sql we can use IFNULL to reolace Null to any value 

SELECT COUNT(distinct
IFNULL(department,' NA'))FROM employees ;


----Hightest salay ---CTE

with CTE AS 
(SELECT ID,NAME,DEPT,salary,
rank() over (order by salary desc) as rnk
from emp)
select ID,NAME,DEPT,salary from cte where rnk =1



with cte1 as (
select id, name,salary,dept,
dense_rank() over (partition by dept order by salary desc) as dense_rnk
from emp)
select id,name,salary,dept frpm cte1 where dense_rnk=1

------Lead and lag---

Lead----it is used to swift in upword direction and swifted area will display NULL
select id,name,salary,dept,
lead(salary ,1) over(order by salary desc) as ld
from emp

Lag-----it is used to swift in downword direction 
select id,name,salary,dept,
lag(salary ,1) over(order by salary desc) as ld
from emp



