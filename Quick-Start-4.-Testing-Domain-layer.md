Add a new test project to the solution and name it `Domain.Test`.

[[/images/create_project_domain_test.png]]

Add following references to project:

 * *Domain* project 
 * `NHibernate` assembly

Add new NHibernate configuration file `hibernate.cfg.xml` to project and set its property "Copy to output directory" to "Copy if newer".

	<?xml version="1.0" encoding="utf-8" ?>

	<hibernate-configuration  xmlns="urn:nhibernate-configuration-2.2" >
		<session-factory name="NHibernate.Test">
			<property name="connection.driver_class">NHibernate.Driver.SqlClientDriver</property>
			<property name="connection.connection_string">
				Server=localhost;Initial Catalog=QuickStartDB;Integrated Security=SSPI;
			</property>
			<property name="dialect">NHibernate.Dialect.MsSql2005Dialect</property>
			<property name="show_sql">false</property>
			<property name="query.substitutions">true 1, false 0, yes 1, no 0</property>
			<property name="current_session_context_class">thread_static</property>
			<mapping assembly="Domain"/>
		</session-factory>
	</hibernate-configuration>

Then write following simple test to create all types of declared entities.

    using System;
    using Microsoft.VisualStudio.TestTools.UnitTesting;
    
    using GenieLamp.Examples.QuickStart.Domain.QuickStart;
    using GenieLamp.Examples.QuickStart.Persistence;
    
    namespace Domain.Test
    {
        [TestClass]
        public class UnitTest1
        {
            [TestMethod]
            public void TestMethod1()
            {
                Customer c1 = new Customer()
                {
                    Code = "C001",
                    Name = "BlueHat Inc.",
                    Email = "contact@bluehatinc.com"
                };
                c1.Save();
    
                Product prod1 = new Product()
                {
                    Reference = "P01",
                    Name = "Apple jus 50cl"
                };
                prod1.Save();
    
                Product prod2 = new Product()
                {
                    Reference = "P02",
                    Name = "Orange jus 25cl"
                };
                prod2.Save();
    
                NHibernate.ITransaction tx = SessionManager.GetSession().BeginTransaction();
                try
                {
                    PurchaseOrder po1 = new PurchaseOrder()
                    {
                        Number = "PO0001",
                        Customer = c1,
                        IssueDate = DateTime.Now.Date
                    };
                    po1.Save(tx);
    
                    PurchaseOrderLine line1 = new PurchaseOrderLine()
                    {
                        PurchaseOrder = po1,
                        Position = 1,
                        Product = prod1,
                        Price = 10.5M,
                        Quantity = 10
                    };
                    line1.Save(tx);
    
                    PurchaseOrderLine line2 = new PurchaseOrderLine()
                    {
                        PurchaseOrder = po1,
                        Position = 2,
                        Product = prod2,
                        Price = 4.35M,
                        Quantity = 20
                    };
                    line2.Save(tx);
                    tx.Commit();
                }
                catch (Exception)
                {
                    tx.Rollback();
                    throw;
                }
            }
        }
    }

Build the project and run the unit test. If no errors occurred, you can see persisted data.

[[/images/mssql_created_objects.png]]