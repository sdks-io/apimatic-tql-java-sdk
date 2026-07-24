
# Upload Response

## Structure

`UploadResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`UploadResponseData`](../../doc/models/upload-response-data.md) | Optional | - | UploadResponseData getData() | setData(UploadResponseData data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.UploadResponse;
import localhost59618.models.UploadResponseData;

UploadResponse uploadResponse = new UploadResponse.Builder()
    .data(new UploadResponseData.Builder()
        .documentId(UUID.fromString("00002416-0000-0000-0000-000000000000"))
        .invoiceNumber("invoiceNumber0")
        .receivedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .tags(new LinkedHashMap<String, String>() {{
            put("key0", "tags5");
            put("key1", "tags6");
            put("key2", "tags7");
        }})
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .errors(Arrays.asList(
        "errors9",
        "errors0"
    ))
    .isSuccess(false)
    .build();
```

