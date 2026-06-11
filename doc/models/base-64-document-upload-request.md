
# Base 64 Document Upload Request

JSON request to upload a document as a base64-encoded string, linked to an invoice.

*This model accepts additional fields of type Object.*

## Structure

`Base64DocumentUploadRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceNumber` | `String` | Required | The factoring company's invoice number this document is associated with. | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `DocumentType` | [`DocumentType`](../../doc/models/document-type.md) | Required | Document type classification used for categorizing uploaded documents. | DocumentType getDocumentType() | setDocumentType(DocumentType documentType) |
| `Document` | [`Base64Document`](../../doc/models/base-64-document.md) | Required | An optional document to include with the request, encoded as a base64 string. | Base64Document getDocument() | setDocument(Base64Document document) |
| `Tags` | `Map<String, String>` | Optional | Arbitrary key-value metadata tags for this document. | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "invoiceNumber": "invoiceNumber2",
  "documentType": "BillOfLading",
  "document": {
    "content": "JVBERi0xLjQKJcfs...",
    "fileName": "NOA-SwiftLogistics.pdf",
    "contentType": "application/pdf",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "tags": {
    "shortage": "2",
    "palletCount": "14"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

