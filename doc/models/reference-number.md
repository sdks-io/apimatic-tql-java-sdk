
# Reference Number

## Structure

`ReferenceNumber`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ReferenceType` | `Integer` | Optional | - | Integer getReferenceType() | setReferenceType(Integer referenceType) |
| `Value` | `String` | Optional | - | String getValue() | setValue(String value) |

## Example

```java
import localhost59618.models.ReferenceNumber;

ReferenceNumber referenceNumber = new ReferenceNumber.Builder()
    .referenceType(68)
    .value("value8")
    .build();
```

