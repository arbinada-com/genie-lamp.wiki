ServiceStack genie generates both services and interfaces layers for .NET/Mono
You need to download the latest version of [ServiceStack framework](http://www.servicestack.net)

Atribute | Value
---------|-------
type | GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesInterfacesGenie (interface genie)
| GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesGenie (services genie)
assembly | GenieLamp.Genies.ServicesLayer

## Produced files

File name | Description
----------|------------
**Services** |
DomainServices.cs | Implementation of services
DomainServicesHost.cs | Class to use in standalone server application i.e. console or Windows service. Useful for test purposes also.
**Interfaces** |
ServicesInterfaces.cs | Interfaces to querying web-services from .NET/Mono applications
DomainDTO.cs | Data Transfer Objects
DomainDTOAdapters.cs | Adapters for DTO. Using adapters instead of services will made your coding more easy end clean.

## Remarks

At the first time, you should manually add generated files to Visual Studio/Monodevelop project of your services layer and interfaces assemblies.

## Configuration example

	<Genie	name="ServiceStack Services Interfaces"
			  type="GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesInterfacesGenie"
			  assembly="GenieLamp.Genies.ServicesLayer"
			  active="true"
			  outDir="%PROJECT_DIR%/../Services.Interfaces"
			  targetVersion="*">
	</Genie>

	<Genie	name="ServiceStack Services"
			  type="GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesGenie"
			  assembly="GenieLamp.Genies.ServicesLayer"
			  active="true"
			  outDir="%PROJECT_DIR%/../Services"
			  targetVersion="*">
	</Genie>
