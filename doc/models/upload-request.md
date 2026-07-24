
# Upload Request

*This model accepts additional fields of type Object.*

## Structure

`UploadRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Content` | `String` | Optional | - | String getContent() | setContent(String content) |
| `ContentType` | `String` | Optional | - | String getContentType() | setContentType(String contentType) |
| `DocumentType` | `Integer` | Optional | - | Integer getDocumentType() | setDocumentType(Integer documentType) |
| `FileName` | `String` | Optional | - | String getFileName() | setFileName(String fileName) |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `Tags` | `Map<String, String>` | Optional | - | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import localhost59618.ApiHelper;
import localhost59618.models.UploadRequest;

UploadRequest uploadRequest = new UploadRequest.Builder()
    .content("content6")
    .contentType("contentType8")
    .documentType(130)
    .fileName("fileName6")
    .invoiceNumber("invoiceNumber2")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

