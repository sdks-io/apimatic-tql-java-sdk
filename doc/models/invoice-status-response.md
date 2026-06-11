
# Invoice Status Response

Current processing state of an invoice, including any outstanding exceptions that require resolution.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceStatusResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LoadNumber` | `String` | Optional | The TQL load number this invoice was submitted against. | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `InvoiceNumber` | `String` | Optional | The factoring company's invoice number. | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `Status` | [`InvoiceStatus`](../../doc/models/invoice-status.md) | Optional | Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`. | InvoiceStatus getStatus() | setStatus(InvoiceStatus status) |
| `ReceivedAt` | `LocalDateTime` | Optional | UTC timestamp when the invoice was received. | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `CompletedAt` | `LocalDateTime` | Optional | UTC timestamp when processing completed (null if still in progress). | LocalDateTime getCompletedAt() | setCompletedAt(LocalDateTime completedAt) |
| `TotalChargeAmount` | `Double` | Optional | Sum of all charge amounts on the invoice. | Double getTotalChargeAmount() | setTotalChargeAmount(Double totalChargeAmount) |
| `Currency` | `String` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. | String getCurrency() | setCurrency(String currency) |
| `Documents` | [`List<DocumentType>`](../../doc/models/document-type.md) | Optional | Documents uploaded and linked to this invoice. Each entry indicates the document type. Empty array means no documents have been received yet. | List<DocumentType> getDocuments() | setDocuments(List<DocumentType> documents) |
| `Exceptions` | [`List<InvoiceException>`](../../doc/models/invoice-exception.md) | Optional | Outstanding exceptions that need resolution. Empty array means no issues. | List<InvoiceException> getExceptions() | setExceptions(List<InvoiceException> exceptions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": "Received",
  "totalChargeAmount": 2750,
  "currency": "USD",
  "documents": [
    "BillOfLading",
    "ProofOfDelivery",
    "RateConfirmation"
  ],
  "loadNumber": "loadNumber8",
  "invoiceNumber": "invoiceNumber4",
  "receivedAt": "2016-03-13T12:52:32.123Z",
  "completedAt": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

