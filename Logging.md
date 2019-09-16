Logging Module tracks ETL data flow activities into an audit log table. 

Audit log keeps session, package, user, object details and other important information to quickly analyze and address the data loading and ETL performance issues.

## Methods

* log.info
* log.warning
* log.error
* log.read


```sql
EXEC log.read @sessionNo = 'DAILY-20190701', @pakageName = 'ETL', @objectName = 'stage.Customer'
```