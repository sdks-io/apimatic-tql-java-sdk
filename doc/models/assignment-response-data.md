
# Assignment Response Data

*This model accepts additional fields of type Object.*

## Structure

`AssignmentResponseData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AssignmentId` | `UUID` | Optional | - | UUID getAssignmentId() | setAssignmentId(UUID assignmentId) |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `EffectiveDate` | `LocalDate` | Optional | - | LocalDate getEffectiveDate() | setEffectiveDate(LocalDate effectiveDate) |
| `RecordedAt` | `LocalDateTime` | Optional | - | LocalDateTime getRecordedAt() | setRecordedAt(LocalDateTime recordedAt) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.AssignmentResponseData;
import localhost59618.models.Carrier;

AssignmentResponseData assignmentResponseData = new AssignmentResponseData.Builder()
    .assignmentId(UUID.fromString("0000190e-0000-0000-0000-000000000000"))
    .carrier(new Carrier.Builder()
        .carrierName("carrierName0")
        .dotNumber("dotNumber6")
        .mcNumber("mcNumber0")
        .scac("scac2")
        .build())
    .effectiveDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .recordedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .status(248)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

