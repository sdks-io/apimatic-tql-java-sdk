
# Line Item

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `FreightClass` | `Double` | Optional | - | Double getFreightClass() | setFreightClass(Double freightClass) |
| `HandlingUnit` | `String` | Optional | - | String getHandlingUnit() | setHandlingUnit(String handlingUnit) |
| `HandlingUnitCount` | `Integer` | Optional | - | Integer getHandlingUnitCount() | setHandlingUnitCount(Integer handlingUnitCount) |
| `ItemId` | `String` | Optional | - | String getItemId() | setItemId(String itemId) |
| `Weight` | `Double` | Optional | - | Double getWeight() | setWeight(Double weight) |
| `WeightUnit` | `String` | Optional | - | String getWeightUnit() | setWeightUnit(String weightUnit) |

## Example

```java
import localhost59618.models.LineItem;

LineItem lineItem = new LineItem.Builder()
    .description("description6")
    .freightClass(52.02D)
    .handlingUnit("handlingUnit8")
    .handlingUnitCount(146)
    .itemId("itemId8")
    .build();
```

