
# Invoice

An invoice object. Properties are organized into logical groups: invoice-level fields at the top, with nested `carrier`, `load`, `payment`, and `documents` objects.

*This model accepts additional fields of type Object.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Uri` | `String` | Optional | Direct URI to retrieve the full invoice status via GET. | String getUri() | setUri(String uri) |
| `InvoiceNumber` | `String` | Optional | The factoring company's invoice number. | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `FactoringCompanyName` | `String` | Optional | Name of the factoring company that submitted this invoice. | String getFactoringCompanyName() | setFactoringCompanyName(String factoringCompanyName) |
| `FactoringCompanyId` | `String` | Optional | Identifier of the factoring company, if provided during submission. | String getFactoringCompanyId() | setFactoringCompanyId(String factoringCompanyId) |
| `Status` | [`InvoiceStatus`](../../doc/models/invoice-status.md) | Optional | Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`. | InvoiceStatus getStatus() | setStatus(InvoiceStatus status) |
| `SubmittedAt` | `LocalDateTime` | Optional | UTC timestamp when the invoice was originally submitted. | LocalDateTime getSubmittedAt() | setSubmittedAt(LocalDateTime submittedAt) |
| `LastUpdatedAt` | `LocalDateTime` | Optional | UTC timestamp of the most recent update to this invoice. | LocalDateTime getLastUpdatedAt() | setLastUpdatedAt(LocalDateTime lastUpdatedAt) |
| `HasClaim` | `Boolean` | Optional | Whether a cargo claim has been filed against this invoice. | Boolean getHasClaim() | setHasClaim(Boolean hasClaim) |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Carrier details associated with this invoice. | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `Load` | [`Load`](../../doc/models/load.md) | Optional | TQL load details associated with this invoice. | Load getLoad() | setLoad(Load load) |
| `Payment` | [`Payment`](../../doc/models/payment.md) | Optional | Payment and billing details for this invoice. | Payment getPayment() | setPayment(Payment payment) |
| `Documents` | [`List<Document>`](../../doc/models/document.md) | Optional | List of documents associated with this invoice. Each entry includes the document ID and its document type. | List<Document> getDocuments() | setDocuments(List<Document> documents) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "uri": "https://api.example.com/api/invoices/FC-INV-2026-00987",
  "invoiceNumber": "FC-INV-2026-00987",
  "factoringCompanyName": "OTR Capital",
  "factoringCompanyId": "OTRCAP-001",
  "status": "Received",
  "submittedAt": "01/19/2026 14:22:00",
  "lastUpdatedAt": "04/02/2026 14:30:00",
  "hasClaim": false,
  "documents": [
    {
      "documentId": "d1e2f3a4-b5c6-7890-abcd-ef1234567890",
      "documentType": "BillOfLading"
    },
    {
      "documentId": "a9b8c7d6-e5f4-3210-fedc-ba0987654321",
      "documentType": "ProofOfDelivery"
    },
    {
      "documentId": "f0e1d2c3-b4a5-6789-0123-456789abcdef",
      "documentType": "RateConfirmation"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

