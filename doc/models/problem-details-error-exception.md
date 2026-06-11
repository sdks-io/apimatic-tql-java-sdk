
# Problem Details Error Exception

[RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) Problem Details response returned for validation errors and other non-success outcomes.

*This model accepts additional fields of type Object.*

## Structure

`ProblemDetailsErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Optional | Short, human-readable summary of the problem type. | String getTitle() | setTitle(String title) |
| `Status` | `Integer` | Optional | HTTP status code. | Integer getStatus() | setStatus(Integer status) |
| `Detail` | `String` | Optional | Detailed, human-readable explanation specific to this occurrence. | String getDetail() | setDetail(String detail) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "title": "Validation Error",
  "status": 400,
  "detail": "The 'loadNumber' field is required and was not provided.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

