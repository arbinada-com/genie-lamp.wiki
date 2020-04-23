Oracle genie generates and updates database layer on Oracle 9 or higher.

Atribute | Value
---------|-------
type | GenieLamp.Genies.Oracle.OracleGenie
assembly | GenieLamp.Genies.Oracle

## Accepted parameters

Parameter name | Description
---------------|-------------
UniqueIndexConstraint | Genie will generate unique indexes instead of constraints
CreateForeignKeyIndex | Indicates to always create an index on foreign key columns
CreateSchema | When "true", indicates to add schema creation to the script. Standard case for Oracle is "one schema for one GL project". If you want use multiple schemas in the same project you should add them manually.
Schema.Password | Provides schema password
Schema.DefaultTablespace | Default table space name of schema
Schema.TempTablespace | Temporary table space name of schema
Schema.GrantDba | When "true", grants DBA privileges to schema, "false" in other case.
UpdateDatabase.Utility | Command line utility to run database updating script
UpdateDatabase.Arguments | Command line utility arguments

## Produced files

File name | Description
----------|------------
CRE_%PROJECT_NAME%.sql | SQL script to create database catalog
UPD_%PROJECT_NAME%.sql | SQL script to update database catalog
DEL_%PROJECT_NAME%.sql | SQL script to delete database catalog

## Remarks

You should create database and tablespaces manually before you begin.
Updating script will not delete anything in your database but will add new elements only (i.e. columns, indexes etc). You should manually remove any database objects before starting update.

## Configuration example

	<Genie     name="OracleDb"
		   type="GenieLamp.Genies.Oracle.OracleGenie"
		   assembly="GenieLamp.Genies.Oracle"
		   active="true"
		   outDir="%PROJECT_DIR%/../SQL/Oracle-%TARGET_VERSION%"
		   outFileName="%PROJECT_NAME%.sql"
		   outFileEncoding="iso-8859-1"
		   updateDatabase="false"
		   targetVersion="10g">
		<Param name="UniqueIndexConstraint" value="true" />
		<Param name="CreateForeignKeyIndex" value="true" />
		<Param name="CreateSchema" value="false" />
		<Param name="Schema.Password" value="masterkey" />
		<Param name="Schema.DefaultTablespace" value="INVENTORY" />
		<Param name="Schema.TempTablespace" value="temp" />
		<Param name="Schema.GrantDba" value="true" />
		<Param name="UpdateDatabase.Utility" value="sqlplus" />
		<Param name="UpdateDatabase.Arguments" value="user/password@DEV01 @%FILE_NAME%" />
	</Genie>
