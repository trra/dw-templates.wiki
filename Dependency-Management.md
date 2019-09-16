Dependency Management Module extends ETL logic with object dependencies cross checks.
each individual object all parent objects successfully finish first.

This allows to execute the same ETL pipeline multiple times.
- it helps run multiple loads in parallel without affecting the others
- allows to continue executing the failed pipeline from the same place where it was last failed.
- execute the same ETL pipeline multiple times as the process skips all successfully finished objects

## Methods

* addDependency

Add new dependency between @srcObjectCode and @destObjectCode.

Session Module checks all parent objects statuses in checkSessionStatus method (see [Session Management](Session-Management))

```sql 
EXEC [etl].[addDependency] @sessionNo, @packageName, @srcObjectCode = 'stage.Customer', @destObjectCode = @objectCode
```

