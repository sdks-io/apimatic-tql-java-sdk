
# Payment

Payment and billing details for this invoice.

*This model accepts additional fields of type Object.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceAmount` | `Double` | Optional | Total invoiced amount. | Double getInvoiceAmount() | setInvoiceAmount(Double invoiceAmount) |
| `PaidAmount` | `Double` | Optional | Amount paid against this invoice so far. | Double getPaidAmount() | setPaidAmount(Double paidAmount) |
| `Currency` | `String` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. | String getCurrency() | setCurrency(String currency) |
| `DueDate` | `LocalDate` | Optional | Payment due date. | LocalDate getDueDate() | setDueDate(LocalDate dueDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "invoiceAmount": 225.0,
  "paidAmount": 0.0,
  "currency": "USD",
  "dueDate": "2026-02-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

