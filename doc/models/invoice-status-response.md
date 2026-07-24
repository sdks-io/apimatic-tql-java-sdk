
# Invoice Status Response

## Structure

`InvoiceStatusResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`InvoiceStatusResponseData`](../../doc/models/invoice-status-response-data.md) | Optional | - | InvoiceStatusResponseData getData() | setData(InvoiceStatusResponseData data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.InvoiceIssue;
import localhost59618.models.InvoiceStatusResponse;
import localhost59618.models.InvoiceStatusResponseData;

InvoiceStatusResponse invoiceStatusResponse = new InvoiceStatusResponse.Builder()
    .data(new InvoiceStatusResponseData.Builder()
        .completedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .currency("currency0")
        .documents(Arrays.asList(
            125,
            126,
            127
        ))
        .issues(Arrays.asList(
            new InvoiceIssue.Builder()
                .code("code6")
                .createdAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
                .exceptionId(UUID.fromString("0000139c-0000-0000-0000-000000000000"))
                .field("field2")
                .message("message8")
                .build()
        ))
        .invoiceNumber("invoiceNumber0")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .errors(Arrays.asList(
        "errors3"
    ))
    .isSuccess(false)
    .build();
```

