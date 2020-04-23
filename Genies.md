Genies are .NET plug-in assemblies that transform logical model to target code.

Genie configuration should be defined in project file. Usually, you don't need declare the same genie more than once but you can do it using different genie's names.

## Genies list

### Persistence layer

* [[SQL Server genie]]
* [[SQLite genie]]
* [[Oracle genie]]

### Domain layer

* [[NHibernate genie]]

### Services layer

* [[ServiceStack genie]]
* [[WCF genie]]

### Reverse engineering (import)

* [[Database schema import genie]]

## Configuration

Genie configuration contains mandatory and optional attributes and elements.

Element/ Attribute | Type | Required? | Description
----------|------|-----------|------------
**Element "Genie"**
name | string | yes | Genie name and/or role. **This name should be unique in your project**. You may use any name corresponding to usage and situation
type | string | yes | Name of type in assembly that is en entry point to genie. See genies description for type name
assembly | string | yes | .NET/Mono assembly name containing genie
active | boolean | no | Indicates whether genie will works during generation. Default "true".
outDir | string | no | Output directory for generated files. Default is substituted value of "%PROJECT_DIR%"
outFileName | string | no | Name or base name of output file(s). Default is "%PROJECT%"
outFileEncoding | string | no | Encoding of output file(s). Default is UTF-8
updateDatabase | boolean | no | Used by some persistence layer genies to force database updating when model was changed. Default is "false"
targetVersion | string | no | Specify target version of platform. Default is "*" that means "any". Usually, specified platform name lead to create sub-directory with same name and place generated files into.
**Sub-element "Param"**| | no | Provide custom parameters to genie
name | string | yes | The name of parameter
value | string | yes | Provided value
**Sub-element "Assistant"**| | no | Define a custom genie assistant that can extend genie functionality and generate additional files
name | string | yes | Genie assistant name or role
type | string | yes | Name of type in assembly that is en entry point to genie assistant
assembly | string | yes | .NET/Mono assembly name containing genie assistant


## Configuration example

	<Genie	name="SqliteDb"
		type="GenieLamp.Genies.Sqlite.SqliteGenie"
		assembly="GenieLamp.Genies.Sqlite"
		active="true"
		outDir="%PROJECT_DIR%/../SQL/Sqlite-%TARGET_VERSION%"
		outFileName="%PROJECT_NAME%.sql"
		targetVersion="3">
	  <Param name="Database.Create" value="false" />
	  <Param name="Database.FileName" value="%PROJECT_NAME%.db" />
	</Genie>
