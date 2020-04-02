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
~~此处有图~~ 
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
~~此处有图~~ 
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
~~此处有图~~ 
> #### 4. PG数值处理
```sql
--Oracle
SELECT 99.0123456789,TO_NUMBER(99.0123456789)
FROM dual
--PG
SELECT 99.0123456789,TO_NUMBER('99.0123456789','999.9999999999')
```
~~此处有图~~ 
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
~~此处有图~~ 
> #### 6. trim与length可兼容
```sql
--Oracle
SELECT LENGTH(' aaa '),LENGTH(TRIM(' aaa ')),LTRIM(' aaa '),RTRIM(' aaa ') 
FROM dual
--PG
SELECT LENGTH(' aaa '),LENGTH(TRIM(' aaa ')),LTRIM(' aaa '),RTRIM(' aaa ') 
```
~~此处有图~~ 
> #### 7. decode与case when
```sql
--Oracle
SELECT DECODE(STUNAME,'小明','true','false') 
FROM STUDENT 
--PG
SELECT case when STUNAME = '小明' then 'true' else 'false' end 
FROM STUDENT 
```
~~此处有图~~ 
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
~~此处有图~~ 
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
~~此处有图~~ 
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
~~此处有图~~ 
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
~~此处有图~~ 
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
~~此处有图~~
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
~~此处有图~~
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
~~此处有图~~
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
~~此处有图~~ 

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
~~此处有图~~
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
~~此处有图~~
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
~~此处有图~~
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
~~此处有图~~
- 分页
```sql
SELECT s1.* 
FROM STUDENT s1
WHERE 1=1 
ORDER BY s1.STUDATE DESC 
limit 10 offset 10*0
```

---
## 补充
> 字符串处理

| 函数                                                                    | 返回值类型          | 描述                                                                                                                                                                                                          | 示例                                                            | 结果                               |
|-----------------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|----------------------------------|
| string\|\|string                                                      | text           | 字符串连接                                                                                                                                                                                                       | select 'Post'\|\|'gresql'\|\|' good\!';                       | Postgresql good\!                |
| string\|\|non\-string或non\-string\|\|string                           | text           | 非字符串与字符串连接                                                                                                                                                                                                  | select 1\|\|' one';                                           | 1 one                            |
| bit\_length\(string\)                                                 | int            | 字符串的位数，注意一个汉字是3个字节                                                                                                                                                                                          | select bit\_length\('one'\);                                  | 24                               |
| char\_length\(string\)                                                | int            | 字符串中字符的个数                                                                                                                                                                                                   | select char\_length\('中国'\);                                  | 2                                |
| length\(string\)                                                      | int            | 字符串中字符个数，同char\_length\(string\)                                                                                                                                                                            | select length\('中国'\);                                        | 2                                |
| length\(string,encoding name\)                                        | int            | 以name的编码格式字符串的字符个数                                                                                                                                                                                          | select length\('中国','GBK'\);                                  | 3                                |
| octet\_length\(string\)                                               | int            | 字符串的字节数                                                                                                                                                                                                     | select octet\_length\('中国'\);                                 | 6                                |
| lower\(string\)                                                       | text           | 将字符串转换成小写                                                                                                                                                                                                   | select lower\('HeLLO'\);                                      | hello                            |
| upper\(string\)                                                       | text           | 将字符串转换成大写                                                                                                                                                                                                   | select lower\('HellO'\);                                      | HELLO                            |
| initcap\(string\)                                                     | text           | 将字符串中每个单词的首字母大写                                                                                                                                                                                             | select initcap\('hello world \!'\);                           | Hello World \!                   |
| overlay\(string placing string from int \[for int\]\)                 | text           | 替换字符串，其中第一个int是开始位置，第二个int是长度，如果没有第二个int则长度默认为第二个字符串的长度                                                                                                                                                     | select overlay\('Txxxxas' placing 'hom' from 2 for 4\);       | Thomas                           |
| replace\(string,string,string\)                                       | text           | 替换字符串，将第一个字符串中的第二个字符串替换成第三个字符串                                                                                                                                                                              | select replace\('Txxxxas','xxxx','hom'\);                     | Thomas                           |
| translate\(string text, from text, to text\)                          | text           | 把string中from字符替换成对应to中的字符，如\('text','tx','nd'\)中t\->n,x\->d,替换后结果为nedn;如果from比to长，则删除from多出的字符，如\('Txxxxas','Txas','hom'\)结果为hooom;如果from中有重复字符，对应顺序也是一一对应的，但是重复字符以第一个为准，如\('txxxa','xxx','abcd'\),结果为taaad | select translate\('Txxxxas','xxxxa','hom'\);                  | Thhhhs                           |
|                                                                       |                |                                                                                                                                                                                                             | select translate\('Txxxxas','Txas','hom'\);                   | hoooom                           |
|                                                                       |                |                                                                                                                                                                                                             | select translate\('txxxa','xxxa','abcd'\);                    | taaad                            |
| position\(substring in string\)                                       | int            | 给定子字符串在字符串的位置                                                                                                                                                                                               | select position\('lo' in 'hello'\);                           | 4                                |
| strpos\(string, substring\)                                           | int            | 功能同上，只是入参顺序相反                                                                                                                                                                                               | select strpos\('hello','lo'\);                                | 4                                |
| substring\(string from int  \[for int\]\)                             | text           | 截取字符串，从from位置截取长度for，如果for省略，则是从from至结尾                                                                                                                                                                     | select substring\('hello world' from 2 for 3\);               | ell                              |
|                                                                       |                |                                                                                                                                                                                                             | select substring\('hello world' from 2\);                     | ell world                        |
| substring\(string,from int\[, for int\]\)                             | text           | 同上                                                                                                                                                                                                          | select substring\('hello world',2,3\);                        | ell                              |
| substring\(string from pattern\)                                      | text           | 截取匹配posix正则表达式的字符串                                                                                                                                                                                          | select substring\('hello world' from '\.\.\.$'\);             | rld                              |
| substring\(string from pattern for escape\)                           | text           | 截取匹配posix正则表达式的字符串,for为转移字符                                                                                                                                                                                 | select substring\('Thomas' from '%\#"o\_a\#"\_' for '\#'\);   | oma                              |
| trim\(\[leading \| trailing \| both\]                                 | text           | 删除字符串头部（leading）,尾部\(trailing\)或两边的空白活\[characters\]字符                                                                                                                                                      | select trim\(both 'x' from 'xxjdhdxxxx'\);                    | jdhd                             |
| \[characters\] from string\)                                          |                |                                                                                                                                                                                                             |                                                               |                                  |
| trim\(\[leading \| trailing \| both\]                                 | text           | 同上                                                                                                                                                                                                          | select trim\(both from '  jdhd   ',' '\);                     | jdhd                             |
| \[from\] string\[, characters\] \)                                    |                |                                                                                                                                                                                                             |                                                               |                                  |
| btrim\(string text \[, characters text\]\)                            | text           | 删除字符串两边指定的字符                                                                                                                                                                                                | select btrim\('xxhhhxxx','x'\);                               | hhh                              |
| rtrim\(string text \[, characterstext\]\)                             | text           | 删除字符串尾部指定的字符                                                                                                                                                                                                | select rtrim\('xxhhhxxx','x'\);                               | xxhhh                            |
| ltrim\(string text \[, characterstext\]\)                             | text           | 删除字符串开头指定的字符                                                                                                                                                                                                | select ltrim\('xxhhhxxx','x'\);                               | hhhxxx                           |
| ascii\(string\)                                                       | int            | 字符串第一个字符的ASCII值                                                                                                                                                                                             | select ascii\('xa'\);                                         | 120                              |
|                                                                       |                |                                                                                                                                                                                                             | select ascii\('x'\);                                          | 120                              |
| chr\(int\)                                                            | text           | 将数字转换成字符                                                                                                                                                                                                    | select chr\(65\);                                             | A                                |
| concat\(str "any" \[, str "any" \[, \.\.\.\] \]\)                     | text           | 连接所有参数，个数不限，类型不限                                                                                                                                                                                            | select concat\('x','man',3\);                                 | xman3                            |
| concat\_ws\(sep text, str "any" \[,str "any" \[, \.\.\.\] \]\)        | text           | 功能同上，只是第一个参数是连接分隔符                                                                                                                                                                                          | select concat\_ws\(',','x','man',3\);                         | x,man,3                          |
| convert\(string bytea,src\_encoding name, dest\_encodingname\)        | text           | 将字符串从指定编码转换至目的编码格式                                                                                                                                                                                          | select convert\('Hello','UTF8','GBK'\);                       | \\x48656c6c6f                    |
| format\(formatstr text \[,formatarg "any" \[, \.\.\.\] \]\)           | text           | 格式化字符串，类似C语言的sprintf,其中n$表示第n个参数                                                                                                                                                                            | select format\('Hello %s, %1$s', 'World'\);                   | Hello World, World               |
| left\(str text, n int\)                                               | text           | 返回字符串前n个字符，n为负数时返回除最后\|n\|个字符以外的所有字符                                                                                                                                                                        | select left\('hello',\-2\);                                   | hel                              |
| right\(str text, n int\)                                              | text           | 返回字符串后n个字符，n为负数时返回除最前\|n\|个字符意外的所有字符                                                                                                                                                                        | select right\('hello',2\);                                    | he                               |
| lpad\(string text, length int \[,fill text\]\)                        | text           | 在字符串开头填充text至长度为length，缺省为空白，如果string的长度已经大于length，则会截断后面多余length的字符                                                                                                                                        | select lpad\('123',5,'0'\);                                   | 123                              |
| rpad\(string text, length int \[,fill text\]\)                        | text           | 在字符串尾部填充text至长度为length，缺省为空白，如果string的长度已经大于length，则会截断后面多余length的字符                                                                                                                                        | select rpad\('he',1,'o'\);                                    | h                                |
| md5\(string\)                                                         | text           | 计算string的md5散列值，并以十六进制返回                                                                                                                                                                                    | select md5\('hello'\);                                        | 5d41402abc4b2a76b9719d911017c592 |
| parse\_ident\(qualified\_identifiertext \[,                           | text\[\]       | 将qualified\_identifier拆分解析到一个数组中，以句点为分隔符。                                                                                                                                                                   | select parse\_ident\('SomeSchema\.someTable'\);               | \{someschema,sometable\}         |
| strictmode booleanDEFAULT true \] \)                                  |                |                                                                                                                                                                                                             |                                                               |                                  |
| pg\_client\_encoding\(\)                                              | name           | 获取当前客户端编码                                                                                                                                                                                                   | select pg\_client\_encoding\(\);                              | UTF8                             |
| quote\_ident\(string text\)                                           | text           | 返回适合SQL语句标志符且使用适当引号的字符串，在字符串两端加双引号，如果字符串中出现双引号，返回结果中将变成两个，如果有2个连续的单引号，返回时只有1个                                                                                                                               | select quote\_ident\('Foo"''"bar'\);                          | "Foo""'""bar"                    |
| quote\_literal\(string text\)                                         | text           | 功能同上，只是内嵌的单引号和双引号被原样保留                                                                                                                                                                                      | select quote\_literal\('Foo"''bar'\);                         | 'Foo"''bar'                      |
| quote\_literal\(value anyelement\)                                    | text           | 将给定值转成text                                                                                                                                                                                                  | select quote\_literal\(45\);                                  | '45'                             |
| quote\_nullable\(string text\)                                        | text           | 功能同quote\_literal\(string text\)，只是参数是NULL时返回NULL                                                                                                                                                           |                                                               |                                  |
| quote\_nullable\(value anyelement\)                                   | text           | 功能同quote\_literal\(value anyelement\)，只是参数为NULL时返回NULL                                                                                                                                                      |                                                               |                                  |
| repeat\(string text, number int\)                                     | text           | 将string重复number次                                                                                                                                                                                            | select repeat\('Hi',2\);                                      | HiHi                             |
| split\_part\(string text,delimiter text, field int\)                  | text           | 将字符串string以delimiter进行分割，并返回第field个子串                                                                                                                                                                       | select split\_part\('1\#2\#3','\#',2\);                       | 2                                |
| to\_hex\(number int or bigint\)                                       | text           | 将数值转换成十六进制                                                                                                                                                                                                  | select to\_hex\(155\);                                        | 9b                               |
| reverse\(str\)                                                        | text           | 将字符串逆序输出                                                                                                                                                                                                    | select reverse\('hello'\);                                    | olleh                            |
| regexp\_split\_to\_array\(stringtext, pattern text \[, flags text\]\) | text\[\]       | 将字符串匹配posix正则表达式分割为字符串数组                                                                                                                                                                                    | select regexp\_split\_to\_array\('hello world', E'\\\\s\+'\); | \{hello,world\}                  |
| regexp\_split\_to\_table\(stringtext, pattern text \[, flagstext\]\)  | setof          | 功能同上，只是以单列形式返回                                                                                                                                                                                              | select regexp\_split\_to\_table\('hello world', E'\\\\s\+'\); | hello                            |
|                                                                       | text           |                                                                                                                                                                                                             |                                                               | world                            |
| regexp\_matches\(string text,pattern text \[, flags text\]\)          | setof text\[\] | 返回string中第一个匹配posix正则表达式的子串，如果flag=g，则返回所有                                                                                                                                                                  | select regexp\_matches\('foobarbequebaz', '\(b\.\.\)','g'\);  | \{bar\}                          |
|                                                                       |                |                                                                                                                                                                                                             |                                                               | \{beq\}                          |
|                                                                       |                |                                                                                                                                                                                                             |                                                               | \{baz\}                          |
| regexp\_replace\(string text,pattern text,                            | text           | 将匹配posix正则表达式的第一个子串替换成指定字符串，如果flag=g，则替换所有                                                                                                                                                                  | select regexp\_replace\('Thomas', '\.\[mN\]a\.', 'M'\);       | ThM                              |
| replacement text\[, flags text\]\)                                    |                |                                                                                                                                                                                                             |                                                               |                                  |

> 数学处理

| 函数                                                            | 返回类型        | 描述                                                              | 例子                                        | 结果           |
|---------------------------------------------------------------|-------------|-----------------------------------------------------------------|-------------------------------------------|--------------|
| abs\(x\)                                                      | （和x类型相同）    | 绝对值                                                             | abs\(\-17\.4\)                            | 17\.4        |
| cbrt\(dp\)                                                    | dp          | 立方根                                                             | cbrt\(27\.0\)                             | 3            |
| ceil\(dp 或者 numeric\)                                         | 与输入相同       | 不小于参数的最小的整数                                                     | ceil\(\-42\.8\)                           | \-42         |
| ceiling\(dp or numeric\)                                      | （与输入相同）     | 不小于参数的最小整数（ceil 的别名）                                            | ceiling\(\-95\.3\)                        | \-95         |
| degrees\(dp\)                                                 | dp          | 把弧度转为角度                                                         | degrees\(0\.5\)                           | 28\.64788976 |
| exp\(dp 或 numeric\)                                           | 与输入相同       | 自然指数                                                            | exp\(1\.0\)                               | 2\.718281828 |
| floor\(dp 或 numeric\)                                         | 与输入相同       | 不大于参数的最大整数                                                      | floor\(\-42\.8\)                          | \-43         |
| ln\(dp 或 numeric\)                                            | 与输入相同       | 自然对数                                                            | ln\(2\.0\)                                | 0\.693147181 |
| log\(dp 或 numeric\)                                           | 与输入相同       | 10 为底的对数                                                        | log\(100\.0\)                             | 2            |
| log\(b numeric, x numeric\)                                   | numeric     | 指定底数的对数                                                         | log\(2\.0, 64\.0\)                        | 6            |
| mod\(y, x\)                                                   | \(和参数类型相同\) | 除法 y/x 的余数（模）                                                   | mod\(9,4\)                                | 1            |
| pi\(\)                                                        | dp          | "π" 常量                                                          | pi\(\)                                    | 3\.141592654 |
| power\(a dp, b dp\)                                           | dp          | 求a的 b 次幂                                                        | power\(9\.0, 3\.0\)                       | 729          |
| power\(a numeric, b numeric\)                                 | numeric     | 求a的 b 次幂                                                        | power\(9\.0, 3\.0\)                       | 729          |
| radians\(dp\)                                                 | dp          | 把角度转为弧度                                                         | radians\(45\.0\)                          | 0\.785398163 |
| random\(\)                                                    | dp          | 0\.0 到 1\.0 之间的随机数值                                             | random\(\)                                |              |
| round\(dp 或者 numeric\)                                        | （与输入相同）     | 圆整为最接近的整数                                                       | round\(42\.4\)                            | 42           |
| round\(v numeric, s int\)                                     | numeric     | 圆整为s位小数数字                                                       | round\(42\.4382, 2\)                      | 42\.44       |
| setseed\(dp\)                                                 | int         | 为随后的 random\(\) 调用设置种子                                          | setseed\(0\.54823\)                       | 1177314959   |
| sign\(dp 或者 numeric\)                                         | （和输入相同）     | 参数的符号（\-1, 0, \+1）                                              | sign\(\-8\.4\)                            | \-1          |
| sqrt\(dp 或者 numeric\)                                         | （和输入相同）     | 平方根                                                             | sqrt\(2\.0\)                              | 1\.414213562 |
| trunc\(dp 或者 numeric\)                                        | （和输入相同）     | 截断（向零靠近）                                                        | trunc\(42\.8\)                            | 42           |
| trunc\(v numeric, s int\)                                     | numeric     | 截断为 s 小数位置的数字                                                   | trunc\(42\.4382, 2\)                      | 42\.43       |
| width\_bucket\(op numeric, b1 numeric, b2 numeric, count in\) | int         | 返回一个桶，这个桶是在一个有 count 个桶， 上界为 b1，下界为 b2 的等深柱图中 operand 将被赋予的那个桶。 | width\_bucket\(5\.35, 0\.024, 10\.06, 5\) | 3            |
