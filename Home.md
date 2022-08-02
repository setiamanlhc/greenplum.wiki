Welcome to the greenplum wiki!

# Create Function Template

```SQL
CREATE OR REPLACE FUNCTION nsps.populate_response() RETURNS VOID
AS
$BODY$

begin


end;
$BODY$


LANGUAGE  PLPGSQL; --SQL EXECUTE ON INITPLAN;

Grant execute on FUNCTION <schema>.<MyFunction>() to public;
```
