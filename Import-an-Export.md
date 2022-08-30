# Import Data using Copy

Import data from CSV using psql CLI. You shall change the name in <> place holder accordingly.
```sql

set pgpassword=<password>

psql --host=<hostIP> --dbname=<DB Name> --username=<DB User Name>

\copy <schema>.<table> FROM 'filename.csv' with delimiter  ',' CSV HEADER;

```
