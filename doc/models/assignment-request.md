
# Assignment Request

## Structure

`AssignmentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `Document` | [`UploadRequest`](../../doc/models/upload-request.md) | Optional | - | UploadRequest getDocument() | setDocument(UploadRequest document) |
| `EffectiveDate` | `LocalDate` | Optional | - | LocalDate getEffectiveDate() | setEffectiveDate(LocalDate effectiveDate) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |

## Example

```java
import java.io.IOException;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.AssignmentRequest;
import localhost59618.models.Carrier;
import localhost59618.models.UploadRequest;

AssignmentRequest assignmentRequest = new AssignmentRequest.Builder()
    .carrier(new Carrier.Builder()
        .carrierName("carrierName0")
        .dotNumber("dotNumber6")
        .mcNumber("mcNumber0")
        .scac("scac2")
        .build())
    .document(new UploadRequest.Builder()
        .content("content0")
        .contentType("contentType2")
        .documentType(98)
        .fileName("fileName0")
        .invoiceNumber("invoiceNumber6")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .effectiveDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .status(246)
    .build();
```

