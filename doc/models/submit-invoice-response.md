
# Submit Invoice Response

Acknowledgement that the invoice was accepted for processing.

*This model accepts additional fields of type Object.*

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceNumber` | `String` | Optional | The factoring company's invoice number (echoed back). | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `Status` | [`InvoiceStatus`](../../doc/models/invoice-status.md) | Optional | Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`. | InvoiceStatus getStatus() | setStatus(InvoiceStatus status) |
| `ReceivedAt` | `LocalDateTime` | Optional | UTC timestamp indicating when the invoice was received. | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "invoiceNumber": "FC-INV-2026-00987",
  "status": "Received",
  "receivedAt": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

