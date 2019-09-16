Unit Test Module contains integrated and automated data flow testing components.

  - special unit tests for slowly-changing dimensions (SCD Type 1/2)
  - estimate rows count for each object data inserts
  - data integrity and quality checks across all ETL processes

## Methods

* assertEqualsInt
* assertEqualsDateTime
* assertEqualsString
* assertTrue
* assertEquals
* assertNotEquals


```sql
-- sample tests
SELECT 
  @checkTotalQuantity = test.assertEqualsInt('checkTotalQuantity (source row quantity = destination)', expectCount, actualCount)
  @checkQuantityKey = test.assertEqualsInt('checkQuantityKey (destination dimKey = 1)', 1, actualCountKey),
  @checkQuantityPK = test.assertEqualsInt('checkQuantityPK (source row quantity = destination PK)', expectCount, actualCountPK),
  @checkQuantityLimit = test.assertTrue(CONCAT('checkQuantityLimit (between ', @expectCountMin, ' - ', @expectCountMax, ' rows)'), CASE WHEN actualCount BETWEEN @expectCountMin and @expectCountMax THEN 'TRUE' ELSE 'FALSE' END)
```
           