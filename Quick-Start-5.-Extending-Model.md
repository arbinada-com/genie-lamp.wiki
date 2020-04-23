Suppose we want to add `Validate()` operation to purchase order entity. This operation should change value of `Validated` attribute to `true`. Also, we add attribute (property) `TotalAmount` which returns the total amount of the given order.

First approach is very basic, no model modification is required. You should only create new file to extend existing `PurchaseOrder` partial class and add `Validate()` method here.

However, this approach does not give any access to added properties or methods at services layer. Well, we have not yet our services layer but you may want to add it later.

So, the more efficient approach that give access at services layer, too is to define operations and not-persistent attributes in model.

	<Entity name="PurchaseOrder">
                ...
		<Attribute name="TotalAmount" type="currency" persisted="false">
			<Doc>
				<Text lang="en">Return the total amount of the order</Text>
			</Doc>
		</Attribute>
		<Operation name="Validate" access="public">
			<Doc>
				<Text lang="en">Set purchase order state "Validated" to true</Text>
			</Doc>
			<Returns type="void" />	
		</Operation>
	</Entity>

Note that `access="public"` means access at services layer. So if we add services layer, this operation or attribute will be generated for services. When `access="internal"`, these operations and attributes will be visible at domain layer only and ignored by services layer genies.

Rebuild the modeling project and then try to build the solution. You'll get some errors like

    QuickStart.Domain.cs(324,24): error CS0535: 'GenieLamp.Examples.QuickStart.Domain.QuickStart.PurchaseOrder' does not implement interface member 'GenieLamp.Examples.QuickStart.Domain.QuickStart.IPurchaseOrder.TotalAmount'

Now we add new file `PurchaseOrder.cs` to domain solution and write implementing code of interface. Important note: all implementations should be a virtual property or method.

    using System;
    using GenieLamp.Examples.QuickStart.Domain.QuickStart;
    
    namespace GenieLamp.Examples.QuickStart.Domain.QuickStart
    {
        public partial class PurchaseOrder : IPurchaseOrder
        {
            public virtual decimal TotalAmount
            {
                get 
                {
                    decimal amount = 0.0M;
                    foreach (PurchaseOrderLine line in this.Lines)
                    {
                        amount += line.Quantity * line.Price;
                    }
                    return amount;
                }
            }
    
            public virtual void Validate()
            {
                this.Validated = true;
                this.Save();
            }
        }
    }

After building the domain project, you can use new property and method in your code of business logic.