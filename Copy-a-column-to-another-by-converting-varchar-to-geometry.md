# How to Copy a column to another by converting varchar to geometry
***


## Context

After importing a csv file to a database, certain column types are not appropriate; for instance, geometric types.

### Command

`UPDATE <table name> SET <new column> = ST_GeomFromText(<source column>);`

***
