## Oracle与Postgresql对比差异

> ###  一、对比清单
| 序号 | 类型     | Oracle                                    | PG                                                      | 复杂度 | 影响范围   | 备注                  |
|----|--------|-------------------------------------------|---------------------------------------------------------|-----|--------|---------------------|
| 1  | 基本数据类型 | varchar2                                  | varchar                                                 | 低   | 表结构\-低 |                     |
| 2  | 基本数据类型 | date                                      | date/time/timestamp                                     | 低   | 表结构\-低 |                     |
| 3  | 基本数据类型 | null                                      | null                                                    | 低   | 表结构\-低 |                     |
| 4  | 基本数据类型 | clob                                      | text                                                    | 低   | 表结构\-低 |                     |
| 5  | 基本数据类型 | blob                                      | bytea                                                   | 低   | 表结构\-低 |                     |
| 6  | 基本数据类型 | number                                    | smallint/integer/numeric/real/double precision          | 低   | 表结构\-低 |                     |
| 7  | 基本数据类型 | 不支持boolean                                | 支持boolean                                               | 低   | 表结构\-低 |                     |
| 8  | 基本函数   | \|\|                                      | concat\(\)                                              | 低   | 查询\-高  | a'\|\|= 'a'/null    |
| 9  | 基本函数   | trunc\(\)                                 | date\_trunc\(\)                                         | 低   | 查询\-高  |                     |
| 10 | 基本函数   | trunc\(\)                                 | trunc\(\)                                               | 低   | 查询\-高  | 数值处理                |
| 11 | 基本函数   | to\_char\(\)                              | to\_char\(\)                                            | 低   | 查询\-高  |                     |
| 12 | 基本函数   | to\_date\(\)                              | to\_date\(\)                                            | 低   | 查询\-高  |                     |
| 13 | 基本函数   | to\_number\(\)                            | to\_number\(\)                                          | 低   | 查询\-高  |                     |
| 14 | 基本函数   | decode                                    | case when                                               | 低   | 查询\-高  |                     |
| 15 | 基本函数   | procedure                                 | function                                                | 高   | 查询\-高  |                     |
| 16 | 基本函数   | package                                   | function                                                | 不可用 | 查询\-高  |                     |
| 17 | 基本函数   | sysdate                                   | now\(\)/localtimestamp                                  | 低   | 查询\-高  |                     |
| 18 | 基本函数   | sys\_guid\(\)                             | 自建                                                      | 低   | 查询\-低  |                     |
| 19 | 基本函数   | lower\(\)                                 | lower\(\)                                               | 低   | 查询\-低  |                     |
| 20 | 基本函数   | upper                                     | upper                                                   | 低   | 查询\-低  |                     |
| 21 | 基本函数   | nvl\(\)                                   | coalesce\(\)                                            | 低   | 查询\-高  |                     |
| 22 | 基本函数   | round                                     | round                                                   | 低   | 查询\-低  |                     |
| 23 | 基本函数   | trim/ltrim/rtrim                          | trim/ltrim/rtrim                                        | 低   | 查询\-低  |                     |
| 24 | 基本函数   | length                                    | length                                                  | 低   | 查询\-低  |                     |
| 25 | 基本语句   | dual                                      | /                                                       | 低   | 查询\-低  |                     |
| 26 | 基本语句   | row\_number                               | row\_number                                             | 低   | 查询\-低  | 排序分组                |
| 27 | 基本语句   | nulls last                                | nulls last                                              | 低   | 查询\-低  |                     |
| 28 | 基本语句   | select seq\_tab\_name\.nextval from dual; | select next\_val\(seq\_tab\_name\) from dual;           | 低   | 查询\-低  |                     |
| 29 | 基本语句   | 分页：rownum                                 | 分页：limit pageSize offset  \(currentPageNo－1\)\*pagesize | 低   | 查询\-高  | 分页                  |
| 30 | 基本语句   | REGEXP\_COUNT                             | 自建                                                      | 低   | 查询\-低  |                     |
| 31 | 基本语句   | REGEXP\_REPLACE                           | REGEXP\_REPLACE                                         | 低   | 查询\-低  | 参数略有不同              |
| 32 | 基本语句   | REGEXP\_LIKE                              | ~                                                       | 低   | 查询\-低  | 待测试                 |
| 33 | 基本语句   | REGEXP\_SUBSTR                            | substring                                               | 低   | 查询\-低  |                     |
| 34 | 基本语句   | listagg                                   | string\_agg                                             | 中   | 查询\-低  |                     |
| 35 | 基本语句   | rank\(\)                                  | rank\(\)                                                | 低   | 查询\-低  |                     |
| 36 | 基本语句   | CONNECT BY                                | with recursive  as                                      | 高   | 逻辑\-高  | 递归查询                |
| 37 | 基本语句   | pivot                                     | crosstab                                                | 高   | 逻辑\-高  | 行转列                 |
| 38 | 基本语句   | unpivot                                   | row\_to\_json                                           | 高   | 逻辑\-高  | 列转行                 |
| 39 | 基本语句   | with as                                   | with as                                                 | 低   | 查询\-低  |                     |
| 40 | 基本语句   | 游标                                        | 游标                                                      | 中   | 查询\-高  | 有稍微差异               |
| 41 | 基本语句   | table                                     | /                                                       | 低   | 查询\-高  | 无需Table函数，可直接返回游标查询 |
| 42 | 基本语句   | merge into                                | WITH as                                                 | 高   | 查询\-高  |                     |

---
> ### 二、差异对比

> #### 1. 日期&时间的区别
- PG中多种日期时间
```sql
select now()
,current_timestamp
,localtimestamp
,clock_timestamp()
,current_date
,current_time
,localtime
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_1_1.png)

- trunc与date_trunc，为day部分返回不一致
```sql
--Oracle
select to_char(SYSDATE,'YYYY-MM-DD HH:MI:SS'),to_date('2020-03-30','YYYY-MM-DD')
,trunc(SYSDATE,'year')--返回本年的第一天
,trunc(SYSDATE,'month')--返回本月的第一天
,trunc(SYSDATE,'day')--返回本日
FROM dual
--PG
select to_char(now(),'YYYY-MM-DD HH:MI:SS'),to_date('2020-03-30','YYYY-MM-DD')
,date_trunc('year',current_date)--返回本年的第一天
,date_trunc('month',current_date)--//返回本月的第一天
,date_trunc('day',current_date)--//返回本日
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_1_2.png)
> #### 2. PG数据库无sys_guid函数解决
```sql
CREATE or REPLACE FUNCTION "sys_guid"()
RETURNS "pg_catalog"."varchar" AS
$BODY$
DECLARE
v_seed_value varchar(32);
BEGIN
select
md5(
inet_client_addr()::varchar ||
timeofday() ||
inet_server_addr()::varchar ||
to_hex(inet_client_port())
)
into v_seed_value;
return (substr(v_seed_value,1,8) ||
substr(v_seed_value,9,4) ||
substr(v_seed_value,13,4) ||
substr(v_seed_value,17,4) ||
substr(v_seed_value,21,12));
END;
$BODY$
LANGUAGE 'plpgsql' VOLATILE SECURITY DEFINER;
```
> #### 3. PG不会对NULL值进行默认处理,需要concat函数处理
```sql
--Oracle
SELECT NULL,'',nvl(NULL,''),NULL||'',NULL||'a',''||'a'
FROM dual
--PG
SELECT NULL,'',coalesce(NULL,''),NULL||'',NULL||'a',''||'a',
concat(null,'a')
```

![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_3_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_3_2.png)

> #### 4. PG数值处理
```sql
--Oracle
SELECT 99.0123456789,TO_NUMBER(99.0123456789)
FROM dual
--PG
SELECT 99.0123456789,TO_NUMBER('99.0123456789','999.9999999999')
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_4_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_4_2.png)

> #### 5. PG数值四舍五入与精确截取
```sql
--Oracle
SELECT ROUND(0.0123456789,2),--0.01
ROUND(0.0123456789,4),--0.0123
ROUND(0.0123456789,5),--四舍五入--0.01235
trunc(0.0123456789,2),--0.01
trunc(0.0123456789,4),--0.0123
trunc(0.0123456789,5),--精确截取--0.01234
to_char(0.0123456789),--.0123456789
to_char(0.0123456789,'FM990.00000'),--默认四舍五入--0.01235
to_char(trunc(0.0123456789,7),'FM990.0000009')--精确处理--0.0123456
FROM dual
--PG
SELECT ROUND(0.0123456789,2),--0.01
ROUND(0.0123456789,4),--0.0123
ROUND(0.0123456789,5),--四舍五入--0.01235
trunc(0.0123456789,2),--0.01
trunc(0.0123456789,4),--0.0123
trunc(0.0123456789,5),--精确截取--0.01234
to_char(0.0123456789,'999D9999999999'),--    .0123456789
to_char(0.0123456789,'0D999999'),-- 0.012346
to_char(trunc(0.0123456789,7),'0D9999999')--精确处理-- 0.0123456
```

![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_5_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_5_2.png)

> #### 6. trim与length可兼容
```sql
--Oracle
SELECT LENGTH(' aaa '),LENGTH(TRIM(' aaa ')),LTRIM(' aaa '),RTRIM(' aaa ') 
FROM dual
--PG
SELECT LENGTH(' aaa '),LENGTH(TRIM(' aaa ')),LTRIM(' aaa '),RTRIM(' aaa ') 
``` 
> #### 7. decode与case when
```sql
--Oracle
SELECT DECODE(STUNAME,'小明','true','false') 
FROM STUDENT 
--PG
SELECT case when STUNAME = '小明' then 'true' else 'false' end 
FROM STUDENT 
```
> #### 8.REGEXP_COUNT函数解决
```sql
--regexp_count
create or replace function regexp_count(text, text)
returns integer language sql as $$
select count(m)::int
from regexp_matches($1, $2, 'g') m
$$;
```
> #### 9.REGEXP_REPLACE函数区别
```sql
--Oracle
select  regexp_replace('AAAAAAAAAAAAAAAAAAAAAA','([A-Z]{1})','\1-')
FROM  dual--A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-
--PG
select  regexp_replace('AAAAAAAAAAAAAAAAAAAAAA','([A-Z]{1})','\1-','g')--A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-A-
select  regexp_replace('AAAAAAAAAAAAAAAAAAAAAA','([A-Z]{1})','\1-')--A-AAAAAAAAAAAAAAAAAAAAA
```
> #### 10.REGEXP_LIKE函数区别
```sql
--Oracle
SELECT s.*
FROM STUDENT s 
WHERE 1=1
AND REGEXP_LIKE(s.ID,'^[B]+')
--PG
select s.*
from student s 
WHERE 1=1
and s.id ~ '^[B]+'
```
> #### 11.REGEXP_SUBSTR函数区别
```sql
--Oracle
SELECT REGEXP_SUBSTR('4A','[AB]$') 
FROM dual--A
--PG
SELECT substring('4A','[AB]$') --A
```
> #### 12.LISTAGG函数区别
```sql
--Oracle
SELECT s.AGE,LISTAGG(s.STUNAME,',') WITHIN GROUP (ORDER BY s.STUDATE DESC) AS STUNAME 
FROM STUDENT s 
GROUP BY s.AGE 
--PG
SELECT s.AGE,
string_agg(s.stuname ,',' order by s.studate desc) as STUNAME
FROM STUDENT s 
GROUP BY s.AGE 
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_12_1.png)

> #### 13.CONNECT BY递归树查询略有不同
```sql
--Oracle
SELECT *
FROM 
(
	SELECT a2.id, a2.pid，a2.areaname,SYS_CONNECT_BY_PATH(a2.id, '\') AS path,
	       SYS_CONNECT_BY_PATH(a2.areaname , '\') AS pathname,LEVEL,
	       ROW_NUMBER() OVER (PARTITION BY a2.ID ORDER BY LEVEL DESC ) AS rn
	FROM  area a2 
	start WITH a2.id is not NULL
	CONNECT BY PRIOR a2.id = pid 
)
WHERE 1=1
AND rn = 1
ORDER BY ID 

--PG
with recursive t_result(id,pid,areaname,path,pathname,level) as (
	select a2.id ,a2.pid,a2.areaname,'' as path,'' as pathname,1 as level
	from area a2
	where 1=1
	and a2.id is not null 
	union all 
	select a2.id,a2.pid,a2.areaname,a4.path||'\'||a2.pid as path, 
	a4.pathname||'\'||a4.areaname  as pathname,a4.level + 1
	from (select a2.id ,a2.pid,a2.areaname,'' as path,'' as pathname,1 as level from area a2) a2,t_result a4
	where 1=1 and a2.pid = a4.id 
)
select r.*
from 
(
	select r.id,r.pid,r.areaname,r.path,r.pathname,r.level,
	row_number() over(partition  by r.id order by level desc) as rn
	from (
	select r.id,r.pid,r.areaname,r.path||'\'||r.id as path ,r.pathname||'\'||r.areaname as pathname,level
	from t_result r
	) r
) r
where 1=1 and r.rn = 1
order by r.id
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_13_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_13_2.png)


> #### 14.pivot和unpivot函数区别
```sql
--Oracle
--行转列
SELECT * 
FROM (
	SELECT stuname,SCOre,CLASSNAME  FROM STUDENTSCORE
) 
pivot(max(SCORE) FOR classname IN ('语文' AS 语文,'数学' AS 数学,'英语' AS 英语))

--列转行
WITH a AS (
	SELECT * 
	FROM (
		SELECT stuname,SCOre,CLASSNAME  FROM STUDENTSCORE
	) 
	pivot(max(SCORE) FOR classname IN ('语文' AS 语文,'数学' AS 数学,'英语' AS 英语))
)
SELECT *
FROM a unpivot(SCOre FOR CLASSNAME IN (语文,数学,英语))

--PG
--需增加扩展包
create extension tablefunc;

--行转列
select * from crosstab(
-- 这个是需要进行行列变换的源SQL ， 数据源。    
 -- group by 为指定字段，order by 为数据合并字段
$$SELECT stuname,CLASSNAME,MAX(SCOre)  
FROM STUDENTSCORE
group by 1,2 order by 1$$,
'select distinct CLASSNAME from STUDENTSCORE'
) as (stuname varchar,"语文" numeric,"数学" numeric,"英语" numeric)

--列转行
with a as (
	select * from crosstab(
-- 这个是需要进行行列变换的源SQL ， 数据源。    
 -- group by 为指定字段，order by 为数据合并字段
	$$SELECT stuname,CLASSNAME,MAX(SCOre)  
	FROM STUDENTSCORE
	group by 1,2 order by 1$$,
	'select distinct CLASSNAME from STUDENTSCORE'
	) as (stuname varchar,"语文" numeric,"数学" numeric,"英语" numeric)
	order by 1
),
b as (
select stuname, jsonb_each(row_to_json(a)::jsonb - 'stuname'::varchar) as res from a
)
select  stuname,(b.res).key as classname,(b.res).value as sum 
from b
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_14_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_14_2.png)


> #### 15.游标多种写法的区别
```sql
--Oracle
--For 循环游标
--（1）定义游标
--（2）定义游标变量
--（3）使用for循环来使用这个游标
declare
       --类型定义
       cursor c_job
       is
       select s.*
       from STUDENT s ;
       --定义一个游标变量v_cinfo c_emp%ROWTYPE ，该类型为游标c_emp中的一行数据类型
       c_row STUDENT%rowtype;
begin
       for c_row in c_job loop
         dbms_output.put_line(c_row.id||'-'||c_row.STUNAME||'-'||c_row.REMAKE||'-'||c_row.AGE);
       end loop;
end;

--FOR LOOP
begin
      FOR obj IN (
	      WITH a AS (
			SELECT * 
			FROM (
				SELECT stuname,SCOre,CLASSNAME  FROM STUDENTSCORE
			) 
			pivot(max(SCORE) FOR classname IN ('语文' AS 语文,'数学' AS 数学,'英语' AS 英语))
		)
		SELECT *
		FROM a unpivot(SCOre FOR CLASSNAME IN (语文,数学,英语))
      ) LOOP 
      
      dbms_output.put_line(obj.stuname||'-'||obj.classname||'-'||obj.score);
      END LOOP;
end;


--Fetch游标
--使用的时候必须要明确的打开和关闭
declare 
       --类型定义
       cursor c_job
       is
       select s.*
       from STUDENT s ;
       --定义一个游标变量
       c_row STUDENT%rowtype;
begin
       open c_job;
         loop
           --提取一行数据到c_row
           fetch c_job into c_row;
           --判读是否提取到值，没取到值就退出
           --取到值c_job%notfound 是false 
           --取不到值c_job%notfound 是true
           exit when c_job%notfound;
            dbms_output.put_line(c_row.id||'-'||c_row.STUNAME||'-'||c_row.REMAKE||'-'||c_row.AGE);
         end loop;
       --关闭游标
      close c_job;
end;
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_15_1.png)

```sql
--PG
--非绑定式游标
CREATE OR REPLACE FUNCTION unbound_refcursor()
  RETURNS refcursor AS
$BODY$
declare
	c_row STUDENT%rowtype;
	unbound_refcursor refcursor;
begin
	open unbound_refcursor for execute 'select s.* from STUDENT s';
	loop
		fetch unbound_refcursor into c_row;
		
		if found then
			raise notice '%-%',c_row.id,c_row.stuname;
		else
			exit;
		end if;
	end loop;
	close unbound_refcursor;
	raise notice 'the end of msg...';
	return unbound_refcursor;
exception when others then
	raise exception 'error--(%)',sqlerrm;
end;
$BODY$
LANGUAGE plpgsql;

select unbound_refcursor();
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_15_2.png)

```sql
--PG
--绑定式
CREATE OR REPLACE FUNCTION cursor_demo()
  RETURNS refcursor AS
$BODY$
declare
	c_row STUDENT%rowtype;
	bound_param_cursor cursor for select s.* from STUDENT s;
begin
	open bound_param_cursor;
	loop
		fetch bound_param_cursor into c_row;
		
		if found then
			raise notice '%-%',c_row.id,c_row.stuname;
		else
			exit;
		end if;
	end loop;
	close bound_param_cursor;
	raise notice 'the end of msg...';
	return bound_param_cursor;
exception when others then
	raise exception 'error--(%)',sqlerrm;
end;
$BODY$
LANGUAGE plpgsql;

select cursor_demo();
``` 
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_15_2.png)

```sql
--PG
--非绑定式+with as+动态传参
CREATE OR REPLACE FUNCTION cursor_demo2()
  RETURNS refcursor AS
$BODY$
declare
	c_row STUDENTSCORE%rowtype;
	unbound_refcursor refcursor;
	parm varchar ;
begin
	parm := '小明';
	open unbound_refcursor for 
	with a as (
		select * from crosstab(
	-- 这个是需要进行行列变换的源SQL ， 数据源。    
	 -- group by 为指定字段，order by 为数据合并字段
		$$SELECT stuname,CLASSNAME,MAX(SCOre)  
		FROM STUDENTSCORE
		group by 1,2 order by 1$$,
		'select distinct CLASSNAME from STUDENTSCORE'
		) as (stuname varchar,"语文" numeric,"数学" numeric,"英语" numeric)
		order by 1
	),
	b as (
	select stuname, jsonb_each(row_to_json(a)::jsonb - 'stuname'::varchar) as res from a
	)
	select sys_guid(),s.*--列必须一一对应
	from (
	select  stuname,(b.res).key as classname,(b.res).value as score 
	from b) s
	where 1=1 and s.stuname = parm;
	loop
		fetch unbound_refcursor into c_row;
		
		if found then
			raise notice '%-%',c_row.stuname,c_row.score;
		else
			exit;
		end if;
	end loop;
	close unbound_refcursor;
	raise notice 'the end of msg...';
	return unbound_refcursor;
exception when others then
	raise exception 'error--(%)',sqlerrm;
end;
$BODY$
LANGUAGE plpgsql;

select cursor_demo2();
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_15_3.png)

> #### 16.MERGE INTO的替换写法
```sql
--Oracle
MERGE INTO STUDENTSCORE s 
USING (
	SELECT '小明' AS STUNAME ,'数学' AS CLASSNAME ,90 AS SCORE 
	FROM dual 
	UNION ALL 
	SELECT '小天' AS STUNAME ,'数学' AS CLASSNAME ,100 AS SCORE 
	FROM dual 
) r ON (s.STUNAME = r.stuname AND s.CLASSNAME  = r.CLASSNAME)
WHEN MATCHED THEN 
UPDATE SET s.score = r.score
WHEN NOT MATCHED THEN 
INSERT (s.ID ,s.STUNAME ,s.CLASSNAME ,s.SCORE ) VALUES (SYS_GUID(),r.stuname,r.classname,r.score )
--PG
WITH 
tmp as (
	SELECT '小明' AS STUNAME ,'数学' AS CLASSNAME ,90 AS SCORE 
	UNION ALL 
	SELECT '小天' AS STUNAME ,'数学' AS CLASSNAME ,100 AS SCORE 
),
upsert AS (
	UPDATE STUDENTSCORE 
	SET score = r.score
	FROM tmp r
	WHERE STUDENTSCORE.STUNAME = r.STUNAME and STUDENTSCORE.CLASSNAME = r.CLASSNAME
	RETURNING STUDENTSCORE.*
)
INSERT INTO STUDENTSCORE
SELECT sys_guid(),*
FROM tmp
WHERE NOT EXISTS (
	SELECT 1
	FROM upsert b
	WHERE tmp.STUNAME = b.STUNAME and tmp.CLASSNAME = b.CLASSNAME
);

```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_16_1.png)
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/2_16_2.png)


---
## 测试脚本

> ### Oracle
- 创建
```sql
CREATE TABLE STUDENT (
 STUNAME VARCHAR2(100) NOT NULL,
 ID CHAR(50) NOT NULL,
 STUDATE DATE NOT NULL,
 REMAKE CLOB,
 STUIMAGE BLOB,
 AGE NUMBER,
 CONSTRAINT STUDENT_PK PRIMARY KEY (ID)
)
TABLESPACE EXAMPLE;

CREATE TABLE AREA (
	ID VARCHAR2(100) NOT NULL,
	PID VARCHAR2(100) NOT NULL,
	AREANAME VARCHAR2(100),
	CONSTRAINT AREA_PK PRIMARY KEY (ID)
)
TABLESPACE EXAMPLE;

CREATE TABLE STUDENTSCORE (
	ID VARCHAR2(100),
	STUNAME VARCHAR2(100),
	CLASSNAME VARCHAR2(100),
	SCORE NUMBER(3)
)
TABLESPACE EXAMPLE;
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/Oracle_1.png)

- 插入
```sql
INSERT INTO STUDENT
(STUNAME, ID, STUDATE, REMAKE, STUIMAGE, AGE)
VALUES('小明', sys_guid(), sysdate, '他是一名好学生', null, 10);
INSERT INTO STUDENT
(STUNAME, ID, STUDATE, REMAKE, STUIMAGE, AGE)
VALUES('小天', sys_guid(), sysdate, '他是一名好学生', null, 10);
INSERT INTO STUDENT
(STUNAME, ID, STUDATE, REMAKE, STUIMAGE, AGE)
VALUES('小回', sys_guid(), sysdate, '他是一名好学生', null, 15);                  
INSERT INTO STUDENT
(STUNAME, ID, STUDATE, REMAKE, STUIMAGE, AGE)
VALUES('小哎', sys_guid(), sysdate, '他是一名好学生', null, 15);
INSERT INTO STUDENT
(STUNAME, ID, STUDATE, REMAKE, STUIMAGE, AGE)
VALUES('小云', 'B20D44B9A23BB904E05011AC03001832', sysdate, '他是一名好学生', null, 20);

INSERT INTO area
(id, pid, areaname)
VALUES('000000', '-1', '中国');
INSERT INTO area
(id, pid, areaname)
VALUES('000100', '000000', '湖北');
INSERT INTO area
(id, pid, areaname)
VALUES('000101', '000100', '武汉');
INSERT INTO area
(id, pid, areaname)
VALUES('000200', '000000', '湖南');
INSERT INTO area
(id, pid, areaname)
VALUES('000201', '000200', '长沙');

INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '语文', 68);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '数学', 72);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '英语', 87);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '语文', 79);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '数学', 89);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '英语', 90);
```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/Oracle_2.png)

- 分页
```sql
SELECT s2.*
FROM (
SELECT rownum as row_no, s1.* 
FROM STUDENT s1
WHERE 1=1 AND rownum < 10*1
ORDER BY s1.STUDATE DESC 
) s2
WHERE 1=1
AND s2.row_no > 10*0
```

> ### Postgresql
- 创建
```sql
CREATE TABLE student (
 id char(50) NOT NULL,
 stuname varchar(100) NULL,
 studate timestamp NULL,
 remake text NULL,
 stuimage bytea NULL,
 age int NULL,
 CONSTRAINT student_pk PRIMARY KEY (id)
);

CREATE TABLE area (
	id varchar(100) NOT NULL,
	pid varchar(100) NOT NULL,
	areaname varchar(100) NULL,
	CONSTRAINT area_pk PRIMARY KEY (id)
);

CREATE TABLE studentscore (
	id varchar(100) NULL,
	stuname varchar(100) NULL,
	classname varchar(100) NULL,
	score numeric(3,0) NULL
);

```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/PG_1.png)

- 插入
```sql
INSERT INTO student
(id, stuname, studate, remake, stuimage, age)
VALUES(sys_guid(), '小明', now(), '小明是个好学生', null, 10);
INSERT INTO student
(id, stuname, studate, remake, stuimage, age)
VALUES(sys_guid(), '小天', now(), '小天是个好学生', null, 10);
INSERT INTO student
(id, stuname, studate, remake, stuimage, age)
VALUES(sys_guid(), '小回', now(), '小回是个好学生', null, 15);
INSERT INTO student
(id, stuname, studate, remake, stuimage, age)
VALUES(sys_guid(), '小哎', now(), '小哎是个好学生', null, 15);
INSERT INTO student
(id, stuname, studate, remake, stuimage, age)
VALUES('B20D44B9A23BB904E05011AC03001832', '小云', now(), '小哎是个好学生', null, 20);

INSERT INTO area
(id, pid, areaname)
VALUES('000000', '-1', '中国');
INSERT INTO area
(id, pid, areaname)
VALUES('000100', '000000', '湖北');
INSERT INTO area
(id, pid, areaname)
VALUES('000101', '000100', '武汉');
INSERT INTO area
(id, pid, areaname)
VALUES('000200', '000000', '湖南');
INSERT INTO area
(id, pid, areaname)
VALUES('000201', '000200', '长沙');

INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '语文', 68);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '数学', 72);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小明', '英语', 87);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '语文', 79);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '数学', 89);
INSERT INTO STUDENTSCORE
(ID, STUNAME, CLASSNAME, SCORE)
VALUES(sys_guid(), '小云', '英语', 90);

```
![](https://raw.githubusercontent.com/wiki/kasim996/DB/PGImg/PG_2.png)

- 分页
```sql
SELECT s1.* 
FROM STUDENT s1
WHERE 1=1 
ORDER BY s1.STUDATE DESC 
limit 10 offset 10*0
```