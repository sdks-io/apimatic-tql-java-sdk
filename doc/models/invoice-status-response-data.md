
# Invoice Status Response Data

*This model accepts additional fields of type Object.*

## Structure

`InvoiceStatusResponseData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CompletedAt` | `LocalDateTime` | Optional | - | LocalDateTime getCompletedAt() | setCompletedAt(LocalDateTime completedAt) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `Documents` | `List<Integer>` | Optional | - | List<Integer> getDocuments() | setDocuments(List<Integer> documents) |
| `Issues` | [`List<InvoiceIssue>`](../../doc/models/invoice-issue.md) | Optional | - | List<InvoiceIssue> getIssues() | setIssues(List<InvoiceIssue> issues) |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `LoadNumber` | `String` | Optional | - | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `ReceivedAt` | `LocalDateTime` | Optional | - | LocalDateTime getReceivedAt() | setReceivedAt(LocalDateTime receivedAt) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |
| `TotalChargeAmount` | `Double` | Optional | - | Double getTotalChargeAmount() | setTotalChargeAmount(Double totalChargeAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import java.util.Arrays;
import java.util.UUID;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.InvoiceIssue;
import localhost59618.models.InvoiceStatusResponseData;

InvoiceStatusResponseData invoiceStatusResponseData = new InvoiceStatusResponseData.Builder()
    .completedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .currency("currency6")
    .documents(Arrays.asList(
        47,
        48,
        49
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
    .invoiceNumber("invoiceNumber6")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

