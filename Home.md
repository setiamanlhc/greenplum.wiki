Welcome to the greenplum wiki!

# Create Function Template

```SQL
CREATE OR REPLACE FUNCTION <Schema>.myFunction() RETURNS VOID
AS
$BODY$

begin


end;
$BODY$


LANGUAGE  PLPGSQL; --SQL EXECUTE ON INITPLAN;

Grant execute on FUNCTION <schema>.<MyFunction>() to public;
```


## Create Table
```sql
DO
$$
BEGIN
if exists (select 1 from pg_tables where tablename='<mytable>' and schemaname='myschema')
then 
drop table myschema.mytable;
end if;
END$$;

create table myschema.mytable (
mydate date,
mytext text,
mynumeric numeric,
mytimestamp timestamp
);



```
# Get all Metadata
```sql
---Schema only
select distinct schema_name from information_schema.schemata s 

--List of Tables and columns
select t.table_schema "Schema"
, t.table_type "Object"
, t.table_name "Table Name"
, c.column_name "Column"
, c.data_type "Column Type"
from information_schema.tables t, information_schema.columns c
where t.table_name = c.table_name
```

# User Access
```sql
--list user belong to which group

\du+ <user>


select * from pg_class where relacl::varchar ilike '%jimmy%' and relname = '<tablename>'

gpadmin=# create schema s1;
CREATE SCHEMA
gpadmin=# create table s1.t1(id int);
NOTICE:  Table doesn't have 'DISTRIBUTED BY' clause -- Using column named 'id' as the Greenplum Database data distribution key for this table.
HINT:  The 'DISTRIBUTED BY' clause determines the distribution of data. Make sure column(s) chosen are the optimal data distribution key to minimize skew.
CREATE TABLE
gpadmin=# \dp+ s1.t1;
                          Access privileges
 Schema | Name | Type  | Access privileges | Column access privileges 
--------+------+-------+-------------------+--------------------------
 s1     | t1   | table |                   | 
(1 row)
gpadmin=# grant select on s1.t1 to jimmy;
GRANT
gpadmin=# \dp+ s1.t1;
                             Access privileges
 Schema | Name | Type  |    Access privileges    | Column access privileges 
--------+------+-------+-------------------------+--------------------------
 s1     | t1   | table | gpadmin=arwdDxt/gpadmin+| 
        |      |       | jimmy=r/gpadmin         | 
(1 row)

```
## List all users with their group
```sql
\du+
```


# Send All Query Result to file
```sql
\o <FileName>
```