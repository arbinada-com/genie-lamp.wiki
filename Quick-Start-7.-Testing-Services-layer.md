## View data interactively

As I said, you may do some checking directly from web browser because of `ServiceStack` facilities. The following example shows how to display customer information by its `Id`. You need enter a valid URL only.

    http://localhost:8080/CustomerService/Id/1

[[/images/browse_services_03.png]]

## Testing code

Add new test project to the solution and name it as `Services.Test`.

Add following reference to the project:

 * Services.Interfaces project

Now write some code to test our services. Remember that we have added [[one operation and one non-persistent property|Quick-Start-5.-Extending-Model]] to model, they should be accessible at the services layer. So we test it, too.

    using Microsoft.VisualStudio.TestTools.UnitTesting;
    using GenieLamp.Examples.QuickStart.Services.Adapters.QuickStart;
    using GenieLamp.Examples.QuickStart.Services.Adapters;
    
    namespace Services.Test
    {
        [TestClass]
        public class UnitTest1
        {
            [TestMethod]
            public void TestMethod1()
            {
                // Preparing connection to services
                WebClientFactory.AuthRequired = false;
                WebClientFactory.ServiceUrl = "http://localhost:8080/";
                // Do tests
                PurchaseOrder po = PurchaseOrder.GetByNumber("PO0001");
                PurchaseOrderLineCollection lines =
                    PurchaseOrderLineCollection.GetCollectionByPurchaseOrderId(po.Id);
                decimal total = 0.0M;
                foreach (PurchaseOrderLine line in lines)
                {
                    total += line.Price * line.Quantity;
                }
                Assert.AreEqual(total, po.TotalAmount, "Invalid total amount");
                Assert.IsFalse(po.Validated, "Order is already validated");
                po.Validate();
                Assert.IsTrue(po.Validated, "Order is not validated");
            }
        }
    }

Start console host server before running the test (start it without debugging).

[[/images/console_host.png]]

Now build and run the test.

Check that persistent data (purchase order validating status) was changed too.

[[/images/mssql_modified_data.png]]

## That's all, folks. Hope, it was simple! :)