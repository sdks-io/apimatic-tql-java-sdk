
# Load Slim

## Structure

`LoadSlim`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DeliveryDate` | `LocalDate` | Optional | - | LocalDate getDeliveryDate() | setDeliveryDate(LocalDate deliveryDate) |
| `LoadNumber` | `String` | Optional | - | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `PickupDate` | `LocalDate` | Optional | - | LocalDate getPickupDate() | setPickupDate(LocalDate pickupDate) |
| `Status` | `String` | Optional | - | String getStatus() | setStatus(String status) |

## Example

```java
import localhost59618.DateTimeHelper;
import localhost59618.models.LoadSlim;

LoadSlim loadSlim = new LoadSlim.Builder()
    .deliveryDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .loadNumber("loadNumber6")
    .pickupDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .status("status4")
    .build();
```

