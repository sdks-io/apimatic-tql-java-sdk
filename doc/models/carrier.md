
# Carrier

## Structure

`Carrier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierName` | `String` | Optional | - | String getCarrierName() | setCarrierName(String carrierName) |
| `DotNumber` | `String` | Optional | - | String getDotNumber() | setDotNumber(String dotNumber) |
| `McNumber` | `String` | Optional | - | String getMcNumber() | setMcNumber(String mcNumber) |
| `Scac` | `String` | Optional | - | String getScac() | setScac(String scac) |

## Example

```java
import localhost59618.models.Carrier;

Carrier carrier = new Carrier.Builder()
    .carrierName("carrierName0")
    .dotNumber("dotNumber6")
    .mcNumber("mcNumber0")
    .scac("scac2")
    .build();
```

