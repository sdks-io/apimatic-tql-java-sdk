
# Submit Invoice Response

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`SubmitInvoiceResponseData`](../../doc/models/submit-invoice-response-data.md) | Optional | - | SubmitInvoiceResponseData getData() | setData(SubmitInvoiceResponseData data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.SubmitInvoiceResponse;
import localhost59618.models.SubmitInvoiceResponseData;

SubmitInvoiceResponse submitInvoiceResponse = new SubmitInvoiceResponse.Builder()
    .data(new SubmitInvoiceResponseData.Builder()
        .invoiceNumber("invoiceNumber0")
        .receivedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .status(78)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .errors(Arrays.asList(
        "errors7",
        "errors8"
    ))
    .isSuccess(false)
    .build();
```

