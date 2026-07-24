
# Charge

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Double` | Optional | - | Double getAmount() | setAmount(Double amount) |
| `ChargeCode` | [`ChargeCode`](../../doc/models/charge-code.md) | Optional | - | ChargeCode getChargeCode() | setChargeCode(ChargeCode chargeCode) |
| `Currency` | `String` | Optional | - | String getCurrency() | setCurrency(String currency) |
| `ExternalId` | `String` | Optional | - | String getExternalId() | setExternalId(String externalId) |
| `ItemId` | `String` | Optional | - | String getItemId() | setItemId(String itemId) |

## Example

```java
import localhost59618.models.Charge;
import localhost59618.models.ChargeCode;

Charge charge = new Charge.Builder()
    .amount(167.2D)
    .chargeCode(new ChargeCode.Builder()
        .description("description6")
        .origin(182)
        .value("value8")
        .build())
    .currency("currency8")
    .externalId("externalId4")
    .itemId("itemId0")
    .build();
```

