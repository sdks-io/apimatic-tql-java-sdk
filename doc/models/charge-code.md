
# Charge Code

## Structure

`ChargeCode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `Origin` | `Integer` | Optional | - | Integer getOrigin() | setOrigin(Integer origin) |
| `Value` | `String` | Optional | - | String getValue() | setValue(String value) |

## Example

```java
import localhost59618.models.ChargeCode;

ChargeCode chargeCode = new ChargeCode.Builder()
    .description("description6")
    .origin(182)
    .value("value8")
    .build();
```

