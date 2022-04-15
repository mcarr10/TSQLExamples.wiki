Welcome to the TSQLExamples wiki!

### Create TSQLExample Database
This optional script creates the TSQLExample database with no optional arguments.  It also creates three tables, TableA, TableB, TableC and
inserts a handful of records in each.

### Example-ApproximateRowCountsLargeTables.sql
This script provides approximate row counts using sys.objects, sys.indexes and dm_db_partition stats.  This script should be used on large databases when an exact row count is not needed.
