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

