
# Load Response

## Structure

`LoadResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`LoadResponseData`](../../doc/models/load-response-data.md) | Optional | - | LoadResponseData getData() | setData(LoadResponseData data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.Carrier;
import localhost59618.models.LoadResponse;
import localhost59618.models.LoadResponseData;

LoadResponse loadResponse = new LoadResponse.Builder()
    .data(new LoadResponseData.Builder()
        .bolNumber("bolNumber0")
        .carrier(new Carrier.Builder()
            .carrierName("carrierName0")
            .dotNumber("dotNumber6")
            .mcNumber("mcNumber0")
            .scac("scac2")
            .build())
        .deliveryDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
        .loadNumber("loadNumber4")
        .proNumber("proNumber8")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .errors(Arrays.asList(
        "errors7",
        "errors8",
        "errors9"
    ))
    .isSuccess(false)
    .build();
```

