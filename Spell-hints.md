Sometimes you need to manage the physical implementation options of your logical model. I.e. to specify storage options for different DBMS used on persistent layer.

The term "Spell hint" indicate the additional declaration of target piece of code that may be used in particular cases. Spell hints are the elements of logical model. 

> Note that Genie Lamp supports only declarations of spell hints. These are the Genies which find corresponding hint and inject it into generated code. Every Genie should provide a list of supported hints and accepted properties.


It is recommended to declare Spell Hints in separated file and include them in project.

## Declaration syntax

Here is a base syntax of Spell Hint declaration.

	<SpellHint genie="GenieName" targetVersion="1.2.3" targetType="Type" targetName="Name">
		<Define name="Macro" value="Substitution" />
		<Param name="ParamName" value="Selector">Some code</Param>
		<Param name="SimpleParamName">Another code</Param>
		<Property name="PropertyName" value="Some value" />
		<!CDATA[Default code]]>
	</SpellHint>

Element | Attribute | Required? |Description
--------|-----------|-----------|-----------
SpellHint| | yes | Declare Spell Hint in given model
 | genie | yes | Genie name that you defined in project file
 | targetVersion | no | If genie supports generation depending on target version you may precise that hint will be used for given version only. Hint will be used for all versions if attribute is omitted or have '*' (asterisk) value
 | targetType | yes | Type of logical/physical model element to apply hint. I.e. "Entity" or "Index"
 | targetName | yes | Fully specified name of model element having specified type. Use wild-card "*" for all elements of type or "Schema.*" for all elements in given schema.
Define | | no | Macro definition to use in code
 | name | yes | Name of macro. Use % at the begin and end of definition. I.e. %TABLESPACE%
 | value | yes | Substitution of macro
Param | | no | Parameter to define spell hint produced code depending on given parameter name or the pair param + value.
 | name | yes | Name of parameter
 | value | no | Additional selector to choose spell hint code
Property | | no | Some property provided to Genie for changing produced code. See Genie specification to use accepted names and values.
 | name | yes | Name of property
 | value | yes | Value to provide

You can use CDATA format to define values.

## Simple example

In this example SQLServer Genie will specify to all entities (tables) of schema `Ref` their group of files to store data and some options for all indexes.

	<SpellHint genie="SQLServer" targetType="Entity" targetName="Ref.*">
		<![CDATA[ON REF_FILEGROUP]]>
	</SpellHint>

	<SpellHint genie="SQLServer" targetType="Index" targetName="*">
		<![CDATA[WITH (FILLFACTOR = 100, ONLINE = ON)]]>
	</SpellHint>

Following code is produced:

    CREATE TABLE ref.document_type (
        ...
        -- table definition
        ...
    )
    ON REF_FILEGROUP
    GO
    ...
    CREATE INDEX IX1_state ON dbo.customers(id_country)
    WITH (FILLFACTOR = 100, ONLINE = ON)
    GO

## Parametrization

In some cases you need produce different code for the element of the same type. 

The most simply method is to specify the element name in spell hint declaration. But if you have many elements groups that require the same code you will need to declare spell hint for every element.

The right method in this case is to specify parameters in spell hint declaration and then reference it in the element declaration.

	<Entity name="Document">
		...
		<SpellHintParam name="NameOfParamDeclaredInSpellHint" value="SelectorIfNeeded" />
	</Entity>

> __Important note__
>`SpellHintParam` reference is valid and used for all owned elements so you don't need to define it more than once, normally.
>I.e. `SpellHintParam` defined for entity will be used for its primary identifiers, unique constraints, indexes, foreign keys etc.

## Parametrization example

In this example we define 3 types of storage

* for read-only data tables
* for data tables with binary large objects or texts
* for any other tables

Definition:

	<SpellHint genie="SQLServer" targetType="Entity" targetName="*">
		<Define name="%FILEGROUP%" value="TRACKS_FG" />
		<Param name="Filegroup" value"RO">ON %FILEGROUP%_RO</Param>
		<Param name="Filegroup" value"BLOB">ON %FILEGROUP% TEXTIMAGE_ON(%FILEGROUP%_IMG)</Param>
		<![CDATA[ON %FILEGROUP%]]>
	</SpellHint>

In the model we add references to entities having underlying tables that required specific data storage

	<Entity name="ProductImage">
		...
		<SpellHintParam name="Filegroup" value="BLOB" />
	</Entity>

	<Entity name="UserImage">
		...
		<SpellHintParam name="Filegroup" value="BLOB" />
	</Entity>

	<Entity name="SalesArchive">
		...
		<SpellHintParam name="Filegroup" value="RO" />
	</Entity>

Follwing code is produced:

    CREATE TABLE dbo.product_image (
        ...
    )
    ON TRACKS_FG TEXTIMAGE_ON(TRACKS_FG_IMG)
    GO
    ...
    CREATE TABLE dbo.user_image (
        ...
    )
    ON TRACKS_FG TEXTIMAGE_ON(TRACKS_FG_IMG)
    GO
    ...
    CREATE TABLE dbo.sales_archive (
        ...
    )
    ON TRACKS_FG_RO
    GO
    ...
    CREATE TABLE dbo.any_table (
        ...
    )
    ON TRACKS_FG
    GO
