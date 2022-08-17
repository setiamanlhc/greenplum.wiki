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
