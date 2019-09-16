Session Module allows to execute the ETL objects in isolated session scope. 
Every ETL batch job creates the new unique session number and assigns the list of ETL objects that need to execute in this session. 

```sql
// execute ETL object as part of daily data flow pipeline
EXEC [stage].[spCustomer] @sessionNo = 'DAILY-20190701', @packageName = 'ETL'
```

```sql
// manually execute ETL object (without any dependency checks)
EXEC [stage].[spCustomer] @sessionNo = 'adminSession', @packageName = 'ETL'
```

## Session types

* hourly
* daily
* weekly
* custom (admin session)

## Session statuses

* Waiting
* Ready
* Running
* Failed
* Succeeded

## Methods

* checkSessionStatus
* getSession
* getSessionStatus
* newSession
* setSession
