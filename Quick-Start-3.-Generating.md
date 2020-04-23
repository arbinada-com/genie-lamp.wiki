# Quick start 3. Generating and building code

## Configuring build of modeling project

We need to change some project properties to generate code from Visual Studio. Select "All configuration" and clear all settings on the "NMake" page. Then add spell tool calling as "Build command line". For example:

    D:\Projects\GenieLamp\Bin\Release\GenieLamp.Spell.exe -i QuickStart.Project.xml

[[/images/modeling_project_props.png]]

## Add domain layer project

Now add a domain layer class library project to the solution.

[[/images/create_project_domain.png]]

Delete `Class1.cs` automatically created by project wizard and leave the project empty.

## Generating code

Perform "build" on modeling project and view the output. If no errors occurred during generation and database creation/updating, the output can contains some warning messages. You may suppress them with -w option of spell tool.

### Persistence layer

Some errors may be provoked by the incorrect parameterize of database interactive SQL utility (see SQL Server Genie configuration in [[QuickStart.Project.xml|Quick-Start-2.Modeling]]. In this example we use connection with integrated security (log on as current Windows user) to default instance of SQL Server on your local computer:

    sqlcmd -b -S localhost -i %FILE_NAME%

When you use SQL Server Express, the instance by default is `SQLExpress` so modify it as following

    sqlcmd -b -S .\SQLExpress -i %FILE_NAME%

In other cases check it and modify if need.

When modeling project is successfully built the database will be created:

[[/images/mssql_created_db.png]]

[[SQL Server Genie|SQL-Server-genie]] generates 3 files. `UPD_QuickStart.sql` is used to create or update database catalog. Be aware that updating will add new tables or columns only. Delete objects from database manually if need.

### Domain layer

As we defined in GL project configuration, domain layer files will be generated in `Domain` directory. Hence we need to add following files to NHibernate domain project:

 * DomainSetup.cs
 * DomainSupport.cs
 * QuickStart.Domain.cs
 * QuickStart.Domain.hbm.xml

Make `QuickStart.Domain.hbm.xml` an embedded resource (file properties, "build action" then select "embedded resource").

Add NHibernate references to project (`NHibernate` and `IesiCollection` assemblies).

Now we build domain layer project.

[[/images/solution_01.png]]

## Configuring builds

Uncheck modeling project from automatic build to avoid code regeneration every time when build of entire solution is selected.

[[/images/config_manager_01.png]]