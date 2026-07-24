
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `DueDate` | `LocalDate` | Optional | - | LocalDate getDueDate() | setDueDate(LocalDate dueDate) |
| `InvoiceAmount` | `Double` | Optional | - | Double getInvoiceAmount() | setInvoiceAmount(Double invoiceAmount) |
| `PaidAmount` | `Double` | Optional | - | Double getPaidAmount() | setPaidAmount(Double paidAmount) |

## Example

```java
import localhost59618.DateTimeHelper;
import localhost59618.models.Payment;

Payment payment = new Payment.Builder()
    .currency("currency6")
    .dueDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .invoiceAmount(88.04D)
    .paidAmount(106.6D)
    .build();
```

