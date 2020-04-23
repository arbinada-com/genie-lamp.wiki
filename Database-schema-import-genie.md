Database import genie generates GenieLamp model based on existing relational database model.

Once GL model was imported from existing database, you should continue development by modifying model only. Any merges with existing models aren't provided. 

Atribute | Value
---------|-------
type | GenieLamp.Genies.DbSchemaImport.DbSchemaImportGenie
assembly | GenieLamp.Genies.DbSchemaImport

## Accepted parameters

Parameter name | Required? |Description
---------------|-----------|------------
ProviderName | yes | Valid invariant name of data provider (used in DbProviderFactories.GetFactory). I.e "System.Data.OracleClient" for Oracle databases.
ConnectionString | yes | Valid connection string for specified data provider
DefaultSchema | no| Specifies schema (namespace) for imported entities
DefaultPersistentSchema | no | Specifies persistent schema name for imported entities
Filter.Database | no | Limits import scope by specified database name
Filter.Schema | no | Limits import scope by specified database schema name
Filter.TablesNN | no | Limits import scope by specified tables names. You can define many filters like Filter.Tables1, Filter.Tables2 etc.
Filter.EscapeSymbol | no | Specifies escape symbol for SQL LIKE expression when you need to use "jokers" in table filters, i.e. if tables names contains "_" (underscore) symbol.


## Produced files

File name | Description
----------|------------
Specified by "outFileName" parameters | GenieLamp logical model file (with some physical options)

## Remarks

Only Oracle database import is supported actually.

## Configuration example

	<Genie name="Importer"
		   type="GenieLamp.Genies.DbSchemaImport.DbSchemaImportGenie"
		   assembly="GenieLamp.Genies.DbSchemaImport"
		   active="false"
		   outDir="%PROJECT_DIR%"
		   outFileName="%PROJECT_NAME%.Model.Imported.xml">
		<Param name="ProviderName" value="System.Data.OracleClient" />
		<Param name="ConnectionString" value="Data Source=DB_SRC;User Id=jsmith;Password=Passw0rd;" />
		<Param name="DefaultSchema" value="MyDomain" />
		<Param name="DefaultPersistentSchema" value="MYDOMAIN" />
		<Param name="Filter.Schema" value="MYDOMAIN" /> <!-- Specified schema only -->
		<Param name="Filter.Tables1" value="%" /> <!-- all tables -->
		<Param name="Filter.EscapeSymbol" value="#" /> <!-- Required for table filters, i.e. if table name contains "_" -->
	</Genie>
