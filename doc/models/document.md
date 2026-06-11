
# Document

*This model accepts additional fields of type Object.*

## Structure

`Document`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DocumentId` | `UUID` | Optional | System-generated document identifier. | UUID getDocumentId() | setDocumentId(UUID documentId) |
| `DocumentType` | [`DocumentType`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. | DocumentType getDocumentType() | setDocumentType(DocumentType documentType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "documentId": "00000d2e-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

