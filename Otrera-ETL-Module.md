Pack of ETL components. Extends Azure Data Studio [ETL Code Pack](ETL-Code-Pack) extension templates with the following features

- [Session Management](Session-Management)

  - perform daily, weekly, custom ETL batch loads
  - each ETL session executes independently from the other ETL sessions

- [Dependency Management](Dependency-Management)

  - define cross dependencies between ETL pipeline objects
  - allow to skip the step if object has already been loaded

- [Unit Tests](Unit-Tests) - integrated and automated data flow testing.

  - special unit tests for slowly-changing dimensions (SCD Type 1/2)
  - estimate rows count for each object data inserts
  - data integrity and quality checks across all ETL processes

- [Logging](Logging)

  - track and maintain ETL data flow activities