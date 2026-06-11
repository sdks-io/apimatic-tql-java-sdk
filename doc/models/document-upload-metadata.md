
# Document Upload Metadata

Metadata for the document upload, provided as the `metadata` part of the `multipart/form-data` request. Specifies the invoice linkage, document classification, and optional tags.

*This model accepts additional fields of type Object.*

## Structure

`DocumentUploadMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceNumber` | `String` | Required | The factoring company's invoice number this document is associated with. | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `DocumentType` | [`DocumentType`](../../doc/models/document-type.md) | Required | Document type classification used for categorizing uploaded documents. | DocumentType getDocumentType() | setDocumentType(DocumentType documentType) |
| `FileName` | `String` | Optional | Original file name, if available. | String getFileName() | setFileName(String fileName) |
| `Tags` | `Map<String, String>` | Optional | Arbitrary key-value metadata tags for this document. Keys and values are both strings. Use tags to annotate documents with operational data such as shortage counts, pallet quantities, seal numbers, etc. | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "invoiceNumber": "invoiceNumber8",
  "documentType": "BillOfLading",
  "fileName": "BOL-LD-2026-00142.pdf",
  "tags": {
    "shortage": "2",
    "palletCount": "14",
    "sealNumber": "SN-00482"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

