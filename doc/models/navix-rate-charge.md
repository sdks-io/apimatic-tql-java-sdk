
# Navix Rate Charge

## Structure

`NavixRateCharge`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | - | String getCode() | setCode(String code) |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `Amount` | `Double` | Optional | - | Double getAmount() | setAmount(Double amount) |
| `Rate` | `Double` | Optional | - | Double getRate() | setRate(Double rate) |
| `Quantity` | `Double` | Optional | - | Double getQuantity() | setQuantity(Double quantity) |
| `Qualifier` | [`RatingChargeQualifier`](../../doc/models/rating-charge-qualifier.md) | Optional | - | RatingChargeQualifier getQualifier() | setQualifier(RatingChargeQualifier qualifier) |

## Example

```java
import localhost59618.models.NavixRateCharge;

NavixRateCharge navixRateCharge = new NavixRateCharge.Builder()
    .code("Code0")
    .description("Description6")
    .amount(68.62D)
    .rate(8.02D)
    .quantity(15.96D)
    .build();
```

