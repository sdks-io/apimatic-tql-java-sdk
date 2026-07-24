
# Invoice Issue

## Structure

`InvoiceIssue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | - | String getCode() | setCode(String code) |
| `CreatedAt` | `LocalDateTime` | Optional | - | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `ExceptionId` | `UUID` | Optional | - | UUID getExceptionId() | setExceptionId(UUID exceptionId) |
| `Field` | `String` | Optional | - | String getField() | setField(String field) |
| `Message` | `String` | Optional | - | String getMessage() | setMessage(String message) |
| `Severity` | `Integer` | Optional | - | Integer getSeverity() | setSeverity(Integer severity) |

## Example

```java
import java.util.UUID;
import localhost59618.DateTimeHelper;
import localhost59618.models.InvoiceIssue;

InvoiceIssue invoiceIssue = new InvoiceIssue.Builder()
    .code("code0")
    .createdAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .exceptionId(UUID.fromString("0000126a-0000-0000-0000-000000000000"))
    .field("field6")
    .message("message2")
    .build();
```

