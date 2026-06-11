
# Invoice Exception

A processing exception or discrepancy found during invoice validation.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ExceptionId` | `UUID` | Optional | Unique identifier for this exception. | UUID getExceptionId() | setExceptionId(UUID exceptionId) |
| `Code` | `String` | Optional | Machine-readable exception code. | String getCode() | setCode(String code) |
| `Severity` | [`ExceptionSeverity`](../../doc/models/exception-severity.md) | Optional | Severity level of a processing exception. | ExceptionSeverity getSeverity() | setSeverity(ExceptionSeverity severity) |
| `Message` | `String` | Optional | Human-readable description of the exception. | String getMessage() | setMessage(String message) |
| `Field` | `String` | Optional | The field or area that triggered the exception, if applicable. | String getField() | setField(String field) |
| `CreatedAt` | `LocalDateTime` | Optional | When the exception was identified. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": "MISSING_BOL",
  "severity": "Error",
  "message": "Bill of Lading document has not been uploaded for this invoice.",
  "field": "documents",
  "exceptionId": "00000eaa-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

