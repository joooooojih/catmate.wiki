# JOIN

> ON 대신 WHERE를 쓸 수 있다.
INNER 조인은 MySQL에서는 간략히 JOIN으로 나타낸다. 일반적으로 사용하는 JOIN 이다. 
 핵심은 JOIN뒤에 ON인데, 두 테이블이 결합하는 조건을 나타낸다. 
두 테이블 모두 노래의 _id를 가지고 있으며, 서로 모두 포함하는 레코드를 합쳐서 표현한다. 
 '위 아래' 라는 곡의 id 는 115인데 이 값은 girl_group 테이블에 존재하지 않기 때문에 나오지 않는다.
집합으로 표현하자면 아래와 같다.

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