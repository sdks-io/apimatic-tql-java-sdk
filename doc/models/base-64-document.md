
# Base 64 Document

An optional document to include with the request, encoded as a base64 string.

*This model accepts additional fields of type Object.*

## Structure

`Base64Document`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Content` | `String` | Required | Base64-encoded document content. | String getContent() | setContent(String content) |
| `FileName` | `String` | Required | Original file name including extension. | String getFileName() | setFileName(String fileName) |
| `ContentType` | `String` | Required | MIME type of the document. | String getContentType() | setContentType(String contentType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "content": "JVBERi0xLjQKJcfs...",
  "fileName": "NOA-SwiftLogistics.pdf",
  "contentType": "application/pdf",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

