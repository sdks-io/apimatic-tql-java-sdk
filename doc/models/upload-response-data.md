
# Upload Response Data

*This model accepts additional fields of type Object.*

## Structure

`UploadResponseData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DocumentId` | `UUID` | Optional | - | UUID getDocumentId() | setDocumentId(UUID documentId) |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `ReceivedAt` | `LocalDateTime` | Optional | - | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `Tags` | `Map<String, String>` | Optional | - | Map<String, String> getTags() | setTags(Map<String, String> tags) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import java.util.LinkedHashMap;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.UploadResponseData;

UploadResponseData uploadResponseData = new UploadResponseData.Builder()
    .documentId(UUID.fromString("00000d08-0000-0000-0000-000000000000"))
    .invoiceNumber("invoiceNumber8")
    .receivedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .tags(new LinkedHashMap<String, String>() {{
        put("key0", "tags3");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

