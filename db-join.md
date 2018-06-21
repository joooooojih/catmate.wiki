# JOIN

> ON 대신 WHERE를 쓸 수 있다.
INNER 조인은 MySQL에서는 간략히 JOIN으로 나타낸다. 일반적으로 사용하는 JOIN 이다. 
 핵심은 JOIN뒤에 ON인데, 두 테이블이 결합하는 조건을 나타낸다. 

### INNER 조인
***
SELECT column, column FROM table1 AS t1 JOIN table2 AS t2 ON t1.column = t2.column
***

### LEFT OUTER
***
SELECT column, column FROM table1 AS t1 LEFT OUTER JOIN table2 AS t2 ON t1.column = t2.column
***

### RIGHT OUTER
***
SELECT column, column FROM table1 AS t1 RIGHT OUTER JOIN table2 AS t2 ON t1.column = t2.column
***