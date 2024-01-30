```groovy
orderCreationCustomization {
        rule {
            scope ORDER_LINE_ITEM 
            name "3-4 Product Purchase Discount Rule"
            condition {
                when Numbers.numberInRange(order.planCountExcluding(["PLAN-W0Z43W1"]), 3 , 4)
                and lineItem.planId in ["PLAN-MGNRNMQ", "PLAN-32JYZJY", "PLAN-EY3479J", "PLAN-5291457", "PLAN-TNHN7F1", "PLAN-6C8QYN7"]
            }
            
            lineItemActions {
                applyLineItemDiscount .10
            }
        }

        rule {
            scope ORDER_LINE_ITEM 
            name "5-7 Product Purchase Discount Rule"
            condition {
                when Numbers.numberInRange(order.planCountExcluding(["PLAN-W0Z43W1"]), 5 , 7)
                and lineItem.planId in ["PLAN-MGNRNMQ", "PLAN-32JYZJY", "PLAN-EY3479J", "PLAN-5291457", "PLAN-TNHN7F1", "PLAN-6C8QYN7"]
            }
            
            lineItemActions {
                applyLineItemDiscount .15
            }
        }

        rule {
            scope ORDER_LINE_ITEM 
            name "8 or More Product Purchase Discount Rule"
            condition {
                when order.planCountExcluding(["PLAN-W0Z43W1"]) >= 8
                and lineItem.planId in ["PLAN-MGNRNMQ", "PLAN-32JYZJY", "PLAN-EY3479J", "PLAN-5291457", "PLAN-TNHN7F1", "PLAN-6C8QYN7"]
            }
            
            lineItemActions {
                applyLineItemDiscount .20
            }
        }
    }
```