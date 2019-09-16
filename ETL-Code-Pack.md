Essential pack of Data Warehouse [ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load) code templates

Allows dynamically generate different SQL procedures based on user input parameters

- source schema and table name
- column names to load / use in transformation
- primary key column(s)
- destination schema and table name
- stored procedure name
- etc.

![Demo](images/etl-code-pack-demo.gif)

## Available code templates

Extension ships with free templates.
If you need the extended Data Warehouse templates that utilise Otrera ETL Module components
please send your request to otrera.nz@gmail.com for the Pro version.

|                                                            | SQL Server / Azure SQL | Azure Data Warehouse |
| ---------------------------------------------------------- | :--------------------: | :------------------: |
|                                                            |                        |                      |
| _Basic templates_                                          |                        |                      |
| **Staging table**                                          |                        |                      |
| - Create table                                             |          Free          |         Free         |
| - Upsert                                                   |          Free          |         Free         |
| **External table**                                         |                        |                      |
| - Create table                                             |          Free          |         Free         |
|                                                            |                        |                      |
| _Data Warehouse ETL templates_                             |                        |                      |
| **Staging table**                                          |                        |                      |
| - Recreate and Upsert                                      |          Free          |         Free         |
| - Integrate with Otrera ETL Module components              |          Pro           |         Pro          |
| **SCD Type 1 dimension**                                   |                        |                      |
| - Recreate and Upsert                                      |          Free          |         Free         |
| - Set Deletion Flag (if record's been deleted from source) |          Free          |         Free         |
| - SCD Type 1 unit tests                                    |          Free          |         Free         |
| - Integrate with Otrera ETL Module components              |          Pro           |         Pro          |
| **SCD Type 2 dimension**                                   |                        |                      |
| - Recreate and Upsert                                      |          Free          |         Free         |
| - Set Deletion Flag (if record's been deleted from source) |          Free          |         Free         |
| - SCD Type 2 unit tests                                    |          Free          |         Free         |
| - Integrate with Otrera ETL Module components              |          Pro           |         Pro          |
| **Fact table**                                             |                        |                      |
| - Recreate and Upsert                                      |          Free          |         Free         |
| - Set Deletion Flag (if record's been deleted from source) |          Free          |         Free         |
| - Integrate with Otrera ETL Module components              |          Pro           |         Pro          |
|                                                            |                        |                      |
| [Otrera ETL Module)[Otrera-ETL-Module)                     |          Pro           |         Pro          |
| _Custom User defined templates_                            |          Pro           |         Pro          |
|                                                            |                        |                      |

## Extension Settings

This extension contributes the following settings:

- `etl-code-pack.format`: specify output code format
- `etl-code-pack.key`: access key (default: public)
- `etl-code-pack.repoName`: remote repository address (available in pro version)
- `etl-code-pack.localFolder`: local repository folder
- `etl-code-pack.projectName`: project name (used in code comments)
- `etl-code-pack.author`: author name (used in code comments)
- `etl-code-pack.authorInitials`: author initials (used in code comments)
- `etl-code-pack.settings.alwaysReloadRepo`: always reload template repository (set to "true" if you develop your own custom templates / repository)
- `etl-code-pack.settings.destination`: output destination (File / Window)
- `etl-code-pack.settings.exclusionMaskArray`: regExp exclusions to apply on object name

# Known Issues & Feedback

Please post and view issues on [GitHub](https://github.com/trra/dw-templates/issues)

**Enjoy and contribute to the project!**
