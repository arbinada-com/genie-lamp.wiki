We recommend a [ServiceStack](http://www.servicestack.net) framework for services layer that is very functional on Windows and Linux. WCF is not fully supported at the moment because of compatibility problem on Linux/Mono (i.e. only basic authentication is supported). However, some generation is possible for WCF, too.

## Adding genies

Add `ServicesLayer` genie and services layer configurations to [[QuickStart.Project.xml|Quick-Start-2.-Modeling]] file. First genie will generate services. Second genie will generate interfaces for accessing the services layer from .NET/Mono application.

	<Genie	name="ServiceStack Services"
				  type="GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesGenie"
				  assembly="GenieLamp.Genies.ServicesLayer"
				  active="true"
				  outDir="%PROJECT_DIR%/../Services"
				  targetVersion="*">
		</Genie>

		<Genie	name="ServiceStack Services Interfaces"
				  type="GenieLamp.Genies.ServicesLayer.ServiceStack.ServicesInterfacesGenie"
				  assembly="GenieLamp.Genies.ServicesLayer"
				  active="true"
				  outDir="%PROJECT_DIR%/../Services.Interfaces"
				  targetVersion="*">
		</Genie>

		<Configuration>
				...
				<Layer name="Services">
					<Param name="BaseNamespace" value="GenieLamp.Examples.%PROJECT_NAME%" />
				</Layer>

## Adding services layer projects

Before building the model project, we should add two project of type "C# class library" to the solution. Give their names as `Services` and `Services.Interfaces`. Delete useless automatically added files `Class2.cs`.

Now build the model and include generated files to *Services* and *Services.Interfaces* projects. 

Add following references to `Services.Interfaces` project:

 * System.Runtime.Serialization
 * System.Configuration
 * ServiceStack
 * ServiceStack.Common
 * ServiceStack.Interfaces
 * ServiceStack.ServiceInterface
 * ServiceStack.Text

Add following references to `Services` project:

 * Domain project
 * Services.Interfaces project
 * NHibernate
 * ServiceStack
 * ServiceStack.Common
 * ServiceStack.Interfaces
 * ServiceStack.ServiceInterface
 * ServiceStack.Text

You are ready to build services layer projects.

[[/images/solution_02.png]]

## Adding services hosts

Now we should develop server (host) application to use services layer.

### Console host

This host application can be used for debug and test purposes.

Add new console application project to the solution and name it `Services.ConsoleHost`. 

In the project properties change `Target framework` to non-client profile, i.e from `.NET Framework 4 Client profile` to `.NET Framework 4`.

Add following references to `Services.ConsoleHost` project:

 * Domain project
 * Services project
 * Services.Interfaces project
 * NHibernate
 * ServiceStack
 * ServiceStack.Common
 * ServiceStack.Interfaces
 * ServiceStack.ServiceInterface
 * ServiceStack.Text

**Important**: copy `hibernate.cfg.xml` configuration file from `Domain.Test` project.

Write following simple code in `Program.cs`

    using System;
    
    namespace GenieLamp.Examples.QuickStart.Services.ConsoleHost
    {
        public class Program
        {
            static void Main(string[] args)
            {
                string ServiceUrl = "http://localhost:8080/";
                DomainServicesHost host = new DomainServicesHost();
                host.Init();
                host.Start(ServiceUrl);
    
                Console.WriteLine("Started listening on: " + ServiceUrl);
                Console.WriteLine("AppHost Created at {0}, listening on {1}", DateTime.Now, ServiceUrl);
    
                Console.WriteLine("Press 'Q' or Ctrl+C to stop program");
                Console.CancelKeyPress += new ConsoleCancelEventHandler(
                delegate(object sender, ConsoleCancelEventArgs e)
                {
                    host.Stop();
                });
                while (Console.ReadKey().KeyChar != 'Q') ;
                host.Stop();
            }
        }
    }

Build the project and start console host.

[[/images/console_host.png]]

Now you may investigate all services in standard web browser navigating to specified URL (http://localhost:8080).

[[/images/browse_services_01.png]]

### IIS host

In work...