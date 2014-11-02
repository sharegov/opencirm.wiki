The OpenCIRM Demo is a pre-build package of OpenCiRM with a simple predefined ontology designed to demonstrate core features of the system. The demo doesn't involve a complex deployment with concurrent ontology management, but it does require that you have a supported RDBMs installed. 

# Prerequisites

To install the OpenCiRM, you need to first have a supported database and a supported JDK. Supported means we have tested the system in this environment and we can provide help. It does not necessarily mean that OpenCiRM relies on features not available.

## Environment

* Databases: Oracle 11, Postgres 9.3
* Java : JDK 7+

## Preparing the database

Before running OpenCIRM, you need to create the database schema. You can find the DDL files for your database under `src/sql`. You have to execute those files in your favorite SQL client. The order is important.

### Oracle 

1. Run `src/sql/oracle/schema_oracle.sql`
1. Run `src/sql/oracle/mapped_schema_oracle.sql`
1. Run `src/sql/oracle/schema_views_oracle.sql`
1. Run `src/sql/oracle/mapped_schema_views_oracle.sql`

### Postgres 

1. Run `src/sql/oracle/schema_postgres.sql`
1. Run `src/sql/oracle/mapped_schema_postgres.sql`

# Installing a Pre-build Version

For more about the OpenCiRM relational schema, see [OpenCiRM Schema](OpenCiRM Schema)