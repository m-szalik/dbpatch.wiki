### My patches (that contains stored procedures or functions) are not well interpreted.
If your patch is miss interpreted you can add hint for dbpach plugin to your patch that indicate sql statements. To do this add single line comment starting with **block** text before statement and single line comment after it. Example below:
```sql
-- block - my create function block
CREATE FUNCTION add(integer, integer) RETURNS integer
    AS 'select $1 + $2;'
    LANGUAGE SQL
    IMMUTABLE
    RETURNS NULL ON NULL INPUT;
-- single line comment indicate end of block
```
You can see how your patch is interpreted using **mvn dbpatch:help-parse -Ddbpatch.file=/path/to/sqlFile**

****