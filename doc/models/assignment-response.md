
# Assignment Response

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`AssignmentResponseData`](../../doc/models/assignment-response-data.md) | Optional | - | AssignmentResponseData getData() | setData(AssignmentResponseData data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.AssignmentResponse;
import localhost59618.models.AssignmentResponseData;
import localhost59618.models.Carrier;

AssignmentResponse assignmentResponse = new AssignmentResponse.Builder()
    .data(new AssignmentResponseData.Builder()
        .assignmentId(UUID.fromString("00000754-0000-0000-0000-000000000000"))
        .carrier(new Carrier.Builder()
            .carrierName("carrierName0")
            .dotNumber("dotNumber6")
            .mcNumber("mcNumber0")
            .scac("scac2")
            .build())
        .effectiveDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
        .recordedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .status(78)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .errors(Arrays.asList(
        "errors1"
    ))
    .isSuccess(false)
    .build();
```

