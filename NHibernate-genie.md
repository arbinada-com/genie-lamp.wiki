NHibernate genie generates domain layer for .NET/Mono

Atribute | Value
---------|-------
type | GenieLamp.Genies.NHibernate.NHibernateGenie
assembly | GenieLamp.Genies.NHibernate

## Accepted parameters

Parameter name | Description
---------------|-------------
TargetAssemblyName | Name of assembly built by corresponding project of domain layer

## Produced files

File name | Description
----------|------------
%PROJECT_NAME%.Domain.cs | Domain layer classes (partials) and interfaces
%PROJECT_NAME%.Domain.hbm.xml | Mapping file for NHibernate. You should include it to assembly project as **embedded resource**
%PROJECT_NAME%.DomainSetup.cs | Some methods to initialize domain data. You should start them when deploying application
%PROJECT_NAME%.DomainSuport.cs | Some utility classes to manage domain sessions, queries, localization etc.

## Remarks

At the first time, you should manually add generated files to Visual Studio/Monodevelop project of your domain layer and compile/build it.

## Configuration example

	<Genie name="NHibernate"
		   type="GenieLamp.Genies.NHibernate.NHibernateGenie"
		   assembly="GenieLamp.Genies.NHibernate"
		   active="true"
		   outDir="%PROJECT_DIR%/../Domain"
		   outFileName="%PROJECT_NAME%.Domain.cs"
		   targetVersion="*">
		<Param name="TargetAssemblyName" value="GenieLamp.Examples.%PROJECT_NAME%.Domain" />
	</Genie>