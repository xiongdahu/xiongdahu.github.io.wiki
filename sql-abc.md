---
title: 'SQL-abc'
date: 2016-10-10
tags: 
  - java
  - code
--- 

```
	函数：
	SELECT function(列), FROM 表
	
	1. sql函数有两种： Aggregate 函数的操作面向一系列的值，并返回一个单一的值。avg,count等 Scalar 函数的操作面向某个单一的值，并返回基于输入值的一个单一的值。 uppercase
	
	2. group by语法：
	GROUP BY 语句用于结合Aggregate 函数，根据一个或多个列对结果集进行分组。
	
	SELECT column_name, aggregate_function(another_column_name)
	FROM table_name
	WHERE column_name operator value
	GROUP BY column_name
	举例：
	SELECT Customer,SUM(OrderPrice) FROM Orders
	GROUP BY Customer;
	--如果不用group by，那么就是有的结果是所有客户的订单价格和都是一样的，有的不允许这种语句：SELECT Customer,SUM(OrderPrice) FROM Orders;
	可能结果情况1：
	Customer	SUM(OrderPrice)
	Bush	5700
	Carter	5700
	Bush	5700
	Bush	5700
	Adams	5700
	Carter	5700
	
	可能结果2：
	In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'orders.orderss.Customer'; this is incompatible with sql_mode=only_full_group_by
	
	从msyql5.7.5开始，默认就是sql_mode=only_full_group_by。如果我们将sql语句中改为： SELECT SUM(OrderPrice) FROM Orders;，则正确，只有一行结果，不需要group by。
	
	我们也可以对一个以上的列应用 GROUP BY 语句，就像这样：
	SELECT Customer,OrderDate,SUM(OrderPrice) FROM Orders
	GROUP BY Customer,OrderDate
	group by 在where后，order by之前，主要用于聚集函数的分组
	
	3. HAVING 子句
	在 SQL 中增加 HAVING 子句原因是，WHERE 关键字无法与合计函数一起使用。
	SQL HAVING 语法
	SELECT column_name, aggregate_function(col)
	FROM table_name
	WHERE column_name operator value
	GROUP BY column_name
	HAVING aggregate_function(colu) operator value
	
	where子句中不能使用函数，如果查询条件需要函数，那么就要用HAVING代替
	SELECT Customer,SUM(OrderPrice) FROM Orders
	GROUP BY Customer                     --先执行
	HAVING SUM(OrderPrice)<2000
	
	或者：
	SELECT Customer,SUM(OrderPrice) FROM Orders
	WHERE Customer='Bush' OR Customer='Adams'
	GROUP BY Customer
	HAVING SUM(OrderPrice)>1500   
	4. 声明顺序
	• SELECT [ DISTINCT ]
	• FROM [JOIN ON]
	• WHERE
	• GROUP BY
	• HAVING
	• UNION
	• ORDER BY
	
	join默认就是inner join，但是为了可读性，请明确写出inner
	
	--注意join on中的条件和where中的条件区别，on一般是外键约束，where是查询条件： 特别是在left join，他们的结果是完全不一样的，使用inner join效果是一样的，但是含义完全不同。 
	Consider these queries:
	SELECT *
	FROM Orders
	LEFT JOIN OrderLines ON OrderLines.OrderID=Orders.ID
	WHERE Orders.ID = 12345
	and
	SELECT *
	FROM Orders
	LEFT JOIN OrderLines ON OrderLines.OrderID=Orders.ID 
     AND Orders.ID = 12345
	The first will return an order and its lines, if any, for order number 12345. The second will return all orders, but only order 12345 will have any lines associated with it.
	With an INNER JOIN, the clauses are effectively equivalent. However, just because they are functionally the same, in that they produce the same results, does not mean the two kinds of clauses have the same semantic meaning.
	
	来自 <http://stackoverflow.com/questions/354070/sql-join-where-clause-vs-on-clause> 
	
	 
	举例：
	查询没有选修任何"叶平"老师的课的学生 的学号和姓名
	
	Select Sid,Sname
	From Student
	Where Sid not in 
		(   select Sid
			From SC
			join Course on Course.Cid = Course.Cid
			join Teacher on Teacher.Tid = Course.Tid 
			where Tname = '叶平';
		);
	
	
	5. DISTINCT
	UNION
	ORDER BY 三个在select后面执行，其余都是在之前执行，所以你不能再where子句中使用select中设定的别名。部分执行顺序： 执行顺序：
	FROM  首先得到的是一个笛卡尔积的联合视图表，字段是两个表的和，记录数是两个表的积
	WHERE  使用条件子句筛选得到一个满足条件的新视图，字段数还是那些。记录数可能会变少。
	GROUP BY  将指定字段的值相同的记录合并成一条记录，如果select中有其他字段，需要给出合计函数指定怎么合并该字段，否则出错。
	HAVING   利用HAVING后面的合计函数对上面得到的视图进一步筛选，等价于WHERE,但是where不能有合计函数。
	SELECT    现在从视图中选出我们感兴趣的字段，得到一个select结果视图。
	DISTINCT  还是会有记录的某些字段会有相同值，DISTINCT修饰所有参数，所以要小心；等价于没有合计函数的GROUP BY;
	UNION  
	ORDER BY
	
	
	??有没有什么场合需要同时使用GROUP BY和DISTINCT? 几乎没有
	??如何使用count函数和GROUP BY? 假设有个用户表users，里面有用户名user,用户所在的地点town；查询每个town有多少用户数： select town, count(town) from users group by town;
	
	 SQL入门
	6. sql语句大小写不敏感，但是注意列的名字一定要统一，最好小写。多余空格和换行是会被忽视的,只有分号结束;
	7. sql语句由主句+子句构成。主句是select，update，insert，delete这几个。
	8. 子句是只能跟在主句后面，一个主句有0到多个子句。有的子句是必须的，有的不是；例如SELECT主句必须要有FROM子句（如果没有子句就是处理表达式，作为测试用，例如select 3*2，返回6）；但是ORDER BY 子句是可选的。
	9. 每个主句或者主句都有参数，参数有两种，一种是列名，就是对应数据库的某一列，列名可以是直接列名，也可以是指示列名 例如ORDER BY 3中3表示使用SELECT 主句参数的第三个列名作为ORDER BY 的参数；还有一种是辅助参数类似于DESC ，DISTINCT ,AND,OR,BETWEEN修饰主句或者子句命令的。
	10. 统一名词：参数 ：在这里表示列名或者辅助参数； 结果集 表示查询的结果集合；检索==查询；
	
	select：
	11. SELECT DISTINCT id,name,age FROM info_tbl;--DISTINCT修饰所有参数，所以要小心； 
	12. -- LIMIT row_count
	-- LIMIT skip_index, row_count
	 select * from class limit 10 , -1 ;--  -1表示到最后
	或
	select * from class limit -1 OFFSET 10;--去掉最后10条记录 
	SELECT * FROM table LIMIT 5,10; // 检索记录行 6-15 mysql> SELECT * FROM table LIMIT 95,-1; // 检索记录行 96-last. mysql> SELECT * FROM table LIMIT 5; //检索前 5 个记录行，换句话说，LIMIT n 等价于 LIMIT 0,n。 
	 
	13. sql语句注释：-- 和 /*注释*/
	
	14. ORDER BY 要在sql语句最后； SELECT id, name, age FROM info_tbl ORDER BY 2 DESC,age;
	/* 上面这句中ORDER BY 2中2表示 使用select中参数的第二个即name排序，并且是降序DESC,然后使用age排序。每个DESC /ASC赋值参数只对自己前面的一个列有效*/  
	15. WHERE 子句跟在FROM后面，ORDER BY前面。数值比较不用引号，其他类型的要单引号
	16. WHERE age BETWEEN 12 and 20; WHERE age IS NULL;
	17.  where 多个查询条件 用AND/OR连接； 注意and/or的优先级： SELECT name,price 
	FROM Products  WHERE vend='12' OR vend='31' AND price >=13;--本来是查询编号12和31两个供货商提供的商品中大于13美元的商品名和价格。但是and优先级会导致返回供应商12的所有商品 和供应商31商品中大于13美元的；也就是如下格式 SELECT name,price  FROM Products  WHERE vend='12' OR （vend='31' AND price >=13）;
	所以用括号: SELECT name,price  FROM Products  WHERE (vend='12' OR vend='31') AND price >=13;
	
	18. 上面的OR的写法太啰嗦了,于是有了IN参数
	SELECT name,price  FROM Products  WHERE vend IN ('12','31') AND price >=13; --IN 后面有空格；IN的效率更高，不仅如此，IN可以添加select子句？ 
	19. NOT :where子句中的否定其后条件；  
	20. 通配符  where子句中的LIKE可以使用通配符： select name from info_tbl where name like 'hsiung%';
	注意有些数据格软件会在列的文本类型后面使用空格。这是需要使用函数去掉空格。否则 这些空格就会影响匹配结果。
	
	21. %不会匹配 NULL; Access是*。
	 _匹配单个字符；Access是？
	[]字符集匹配
	少用通配符，如果要用，请用搜索模式最后； 
	22.  字段计算： 列的数据是大小写混合的，但是我们要结果是大写的。城市和邮编在不同的列中，但是打印邮件标签时需要一块显示这两个。这些情况很多，我们需要在检索结果直接得到先要的结果集，而不是得到结果后再手动格式化，也就是SQL语句直接完成这些。 AS创建别名，给结果集新建别名。  拼接：将name 和性别连接并用括号显示得到： name (gender）格式的info表。 使用 +（SQL SERVER ,Access） 或 ||（DB2,Oracle,pgSQL,SQLite3）,mysql mariaDB需要函数concat();
	SELECT name + '(' + gender +')' 
	AS info 
	FROM ...
	或者
	SELECT concat(name , '(' , gender ,')' ) 
	AS info
	FROM ... --mysql/mariaDB
	很多数据库返回结果有列的列宽空格，需要使用RTRIM()函数去掉空格RTRIM(name)
	
	RTRIM() LTRIM() TRIM() 
	
	23. 字段计算的另一个用途就是对检索结果进行计算，
	SELECT item,
		quantity,
		item_price,
		quantity*item_price AS total_money
	FROM oderItems;
	
	24. 函数，函数根据数据库软件不同，使用和支持不同。
	例如MID(),substrate(),substring();
	CAST(),CONVERT();
	now(),Current_date,curdate(),DATE();日期函数的分裂很严重。mysql使用YEAR(date)解析date列的年份；
	
	25. 聚集函数：这个是统一的。 AVG() 返回列的平均值;忽略NULL行；
	COUNT()；如果要计算NULL行使用COUNT(*);
	MAX() MIN()
	SUM()
	DISTINCT 可以用于AVG() SUM()的参数： AVG(DISTINCT price);   
	26. 分组：group by 在where后，order by之前，主要用于聚集函数的分组。
	我们拥有下面这个 "Orders" 表：
	O_Id	OrderDate	OrderPrice	Customer
	1		2008/12/29	1000		Bush
	2		2008/11/23	1600		Carter
	3		2008/10/05	700			Bush
	4		2008/09/28	300			Bush
	5		2008/08/06	2000		Adams
	6		2008/07/21	100			Carter
	现在，我们希望查找每个客户的总金额（总订单）。 要求和，就要SUM,但是sum是整列求和，这个显然不行，如果没有GROUP BY是很困难的，看group by怎么使用： SELECT Customer，SUM(OrderPrice)
	FROM Orders
	GROUP BY Customer;  --注意，GROUP BY的参数都在select的参数列中：
	SELECT Customer,OrderDate,SUM(OrderPrice) FROM Orders
	GROUP BY Customer,OrderDate
	 
	27.  对分组进行过滤 HAVING,HAVING的所有功能和WHERE类似，不过where出现在分组之前，having在分组之后。也就是说where针对行过滤，having针对group过滤。
	在 SQL 中增加 HAVING 子句原因是，WHERE 关键字无法与合计函数一起使用。
	
	
	28. SELECT子句顺序： SELECT FROM WHERE GROUP BY HAVING ORDER BY; 
	29. WHERE子句参数可以是子查询语句；使用子查询最好将SQL语句分行。 顾客表（cid,cname,address），订单表(oid,cid,odate)，订单item表(itemId,oid,pid,quantity,unitprice)，依次是1对多关系。还有商品表(pid,pname,price)现在查询商品名为"beartoy"的所有顾客名： 第一步，从商品表查到beartoy的pid,这里假设pid=1001
	第二步，从订单item表查询所有包含该productId的oid， 从订单表查询所有符合oid的cid.得到符合的cid就可以知道购买了beartoy的顾客名了。 主要是先根据oid->cid: select cid from Orders where oid in (select oid from oitems where pid=1001); 子查询有着性能问题，最好的方式是连接表。 
	30. Join:终于到了杀手锏的功能：  
	如果联结没有WHERE,两个表的所有行会依次匹配，也就是说会有n*m行结果。n,m分别是两个表的行数；
	如果有些行的记录在第二个表没有记录，也会出现。这个结果称为笛卡尔积，也叫cross join. 
	联结的四种形式： inner join(也叫等值联结): 使用where或者 tbl1 inner join tbl2 on … self-join: natural-join:多个表相同的列在返回结果中应该只能出现一次。
	这个是一种规范，需要我们自己完成。平时不用考虑，几乎所有的内联结都是自然联结。 outer-join: 
	31. 组合查询 union 、union all   
	S(S#,SN,SD,SA)S#,SN,SD,SA分别代表学号，学员姓名，所属单位，学员年龄
	C(C#,CN)C#,CN分别代表课程编号，课程名称
	SC(S#,C#,G) S#,C#,G分别代表学号，所选的课程编号，学习成绩
	（1）使用标准SQL嵌套语句查询选修课程名称为’税收基础’的学员学号和姓名?
	答案：select s# ,sn from s where S# in(select S# from c,sc where c.c#=sc.c# and cn=’税收基础’)
	(2) 使用标准SQL嵌套语句查询选修课程编号为’C2’的学员姓名和所属单位?
	答：select sn,sd from s,sc where s.s#=sc.s# and sc.c#=’c2’
	(3) 使用标准SQL嵌套语句查询不选修课程编号为’C5’的学员姓名和所属单位?
	答：select sn,sd from s where s# not in(select s# from sc where c#=’c5’)
	(4)查询选修了课程的学员人数
	答：select 学员人数=count(distinct s#) from sc
	(5) 查询选修课程超过5门的学员学号和所属单位?
	答：select sn,sd from s where s# in(select s# from sc group by s# having count(distinct c#)>5)

```
