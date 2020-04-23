The registry pattern provides some meta-information in your system. Following entities will be added:

* **Entity types** entity - provide persistent collection (table) of domain layer classes and their descriptions extracted from <Doc> element. Types can be selected by full name or by Id. Attributes of entities types are:
    * `Id` - locally or globally (depends on type) type identifier
    * `FullName` - full name of domain layer class (i.e. `Gnu.Erp.Warehousing.Domain.Store`)
    * `ShortName` - name of domain layer class (i.e. Store)
    * `Description` - some documentation provided by model's `Doc` element
* **Registry entity** - provide persistent collection (table) of "registry" objects corresponding to all objects in your system. Every entity provide `Registry` attribute that is a registry object. In other way, registry lets you identify any object in your system by its `RegistryId`. Registry entity have following attributes:
    * `Id` - locally or globally (depends on type) object identifier
    * `EntityType` - type of object (see. Entity types entity)

## Configuration example

	<Pattern name="Registry">
	  <Param name="Schema" value="Core" />
	  <Param name="PersistentSchema" value="STORE" />
	  <Param name="PrimaryId.Type" value="int" />
	</Pattern>

## Configuration parameters

Parameter name | Required? | Description
---------------|-----------|------
Schema | Required | Any valid sub-namespace name
PersistentSchema | Optional | Any valid database schema name. Taken from "Schema" when omitted.
RegistryEntity.Name | Optional | Name of entity that implement "Registry". "EntityRegistry" when omitted.
TypesEntity.Name | Optional | Name of entity that implement "Entity types". "EntityType" when omitted.
PrimaryId.Type | Optional | Type of primary Id (and foreign keys) for all entities created or modified by patterns. Type "uuid" will be used when omitted.

## Use case code exemple

	Currency currency = new Currency();
	currency.Code = "USD";
	currency.Name = "US dollar";
	currency.Save();
	Console.WriteLine("Currency registry:\nId: {0}\nEntity type name: {1}",
		currency.EntityRegistry.Id,
		currency.EntityRegistry.EntityType.ShortName);
