# Formula Guide — E-commerce Order Operations

| Field | Formula pattern | Purpose |
|---|---|---|
| Order_Total_BDT | `=Qty*Unit_Price-Discount+Delivery_Fee` | Calculates the amount payable for the order. |
| COD_Due_BDT | `=IF(Payment_Method="COD",MAX(Order_Total-COD_Collected,0),0)` | Shows the remaining COD amount only for COD orders. |
| Total Orders | `=COUNTA(Orders!A2:A500)` | Counts order IDs. |
| Delivered Orders | `=COUNTIF(Orders!N2:N500,"Delivered")` | Counts delivered orders. |
| Pending Refunds | `=SUMIF(Returns_Refunds!G2:G500,"Pending",Returns_Refunds!F2:F500)` | Adds refund amounts whose status is Pending. |

These are formula patterns, not proof of successful calculation. Check cell references and results against manual test cases in Excel or Google Sheets before publishing as validated.
