
# Submit Invoice Response Data

*This model accepts additional fields of type Object.*

## Structure

`SubmitInvoiceResponseData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `ReceivedAt` | `LocalDateTime` | Optional | - | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.SubmitInvoiceResponseData;

SubmitInvoiceResponseData submitInvoiceResponseData = new SubmitInvoiceResponseData.Builder()
    .invoiceNumber("invoiceNumber0")
    .receivedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .status(102)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

