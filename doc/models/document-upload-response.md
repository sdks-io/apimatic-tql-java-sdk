
# Document Upload Response

Acknowledgement that the document was accepted for processing.

*This model accepts additional fields of type Object.*

## Structure

`DocumentUploadResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DocumentId` | `UUID` | Optional | System-generated unique identifier for this document. | UUID getDocumentId() | setDocumentId(UUID documentId) |
| `InvoiceNumber` | `String` | Optional | The invoice this document was linked to. | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `DocumentType` | [`DocumentType`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. | DocumentType getDocumentType() | setDocumentType(DocumentType documentType) |
| `Status` | [`Status`](../../doc/models/status.md) | Optional | Processing status of this document. | Status getStatus() | setStatus(Status status) |
| `Tags` | `Map<String, String>` | Optional | The tags that were submitted with this document (echoed back). | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `ReceivedAt` | `LocalDateTime` | Optional | UTC timestamp when the document was received. | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "status": "Received",
  "documentId": "0000002a-0000-0000-0000-000000000000",
  "invoiceNumber": "invoiceNumber4",
  "tags": {
    "key0": "tags9"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

