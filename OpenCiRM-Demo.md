The OpenCIRM Demo is a pre-build package of OpenCiRM with a simple predefined ontology designed to demonstrate core features of the system. The demo doesn't involve a complex deployment with concurrent ontology management, but it does require that you have a supported RDBMs installed. 

# Prerequisites

To install the OpenCiRM, you need to first have a supported database and a supported JDK. Supported means we have tested the system in this environment and we can provide help. It does not necessarily mean that OpenCiRM relies on features generally not available in other versions.

## Environment

* Databases: Oracle 11, Postgres 9.3
* Java : JDK 7+

## Preparing the database

**The demo will actually work without a database** - you can load the application and fill out various service case types, but you won't be able to save them. If you that's what you want, just skip all database related steps here.

Before running OpenCIRM, you need to create the database schema. You can find the DDL files for your database under `src/sql`. You have to execute those files in your favorite SQL client. The order is important.

For more about the OpenCiRM relational schema, see [OpenCiRM Schema](OpenCiRM Schema)

### Oracle 

1. Run `src/sql/oracle/schema_oracle.sql`
1. Run `src/sql/oracle/mapped_schema_oracle.sql`
1. Run `src/sql/oracle/schema_views_oracle.sql`
1. Run `src/sql/oracle/mapped_schema_views_oracle.sql`

### Postgres 

1. Run `src/sql/oracle/schema_postgres.sql`
1. Run `src/sql/oracle/mapped_schema_postgres.sql`

### All Databases

After you've created the schema for your database, run the `src/sql/InitDatabase.sql` script which will work on all databases.

Database connection information is configured in the ontology - the OWL files that you find under `src/ontology`. You can edit those files manually, but we'd highly recommend installing Protege (http://protege.stanford.edu) and making the changes through a convenient GUI. 

# Installing a Pre-build Version

At the time of this writing, one aspect of the implementation (the OWL JSON serialization) is currently under revision and the demo already incorporate the changes while the main github branch doesn't. Therefore, downloading the pre-compiled archive is recommended to cloning and building from GitHub. The downloadable archive contains the full source code as well. 

The steps are 

1. Download the latest demo release from https://github.com/sharegov/opencirm/releases. This would be a release tagged with `demo-N` where N is a sequence number. Download one of the opencirm-demo.tgz or opencirm-demo.zip archives.
1. Unzip the archive in a directory of your choice, that's going to be your OPENCIRM_HOME
1. Save the OPENCIRM_HOME/conf/democonfig.json.template file as OPENCIRM_HOME/conf/democonfig.json and edit the new copy by changing all occurrences of {{OPENCIRM_HOME}} to the actual OPENCIRM_HOME directory.
1. Do the same with OPENCIRM_HOME/conf/openontomap.properties.template (saving as openontomap.properties).
1. Make sure your database is up and running and the schema as been created.
1. Configure the database connection in the ontology. This may be the hard part if you are not familiar with editing ontologies. The proper way is to install the Protege OWL Editor, load `src/ontology/cirmdemo.owl` in it and navigate (in the Individuals tab) to `Tangible->Software_Object->DataSource->DatabaseConnection`, then click on `LocalPostgresDatabase` and edit the properties on the right for hasUsername, hasUrl, hasPassword. You can edit that cirmdemo.owl file with a text editor - it's an XML file. Search for the string _LocalPostgresDatabase_ in the context of a `DataPropertyAssertion` and make the necessary changes. If you are using Oracle, then the changes are a bit more involved and you'd need to create a new `DatabaseConnection` individual and set it as a configuration parameter with name _OperationsDatabase_ Protege. 
1. Go to OPENCIRM_HOME in a command prompt and run the `bin\go.cmd` or `bin/go.sh` start script depending on your operating system.

You should see some traces indicating normal startup, about loading ontologies, some warnings about missing typeMappings, about caching going on. 

**Go and try to application on your browser at http://localhost:8182!**

# Making Changes

If you make code changes, you can re-compile with:

`ant compile`

and then kill and restart the application. You can generate Javadocs with:

`ant javadoc`

To changes the metadata driving the application, you'd need the Protege OWL editor - http://protege.stanford.edu/. Using that editor, load the `src/ontology/cirmdemo.owl` and explore, and play with changes. The ontology will be documented as we go along, so for the time being feel free to ask question on https://groups.google.com/forum/#!forum/sharegov.
