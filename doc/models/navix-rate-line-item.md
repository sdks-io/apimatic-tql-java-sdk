
# Navix Rate Line Item

## Structure

`NavixRateLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `HandlingUnit` | `String` | Optional | - | String getHandlingUnit() | setHandlingUnit(String handlingUnit) |
| `HandlingUnitCode` | `String` | Optional | - | String getHandlingUnitCode() | setHandlingUnitCode(String handlingUnitCode) |
| `HandlingUnitCount` | `Double` | Optional | - | Double getHandlingUnitCount() | setHandlingUnitCount(Double handlingUnitCount) |
| `WeightUnit` | `String` | Optional | - | String getWeightUnit() | setWeightUnit(String weightUnit) |
| `Class` | `Double` | Optional | - | Double getClassField() | setClassField(Double classField) |
| `Height` | `Double` | Optional | - | Double getHeight() | setHeight(Double height) |
| `Width` | `Double` | Optional | - | Double getWidth() | setWidth(Double width) |
| `Length` | `Double` | Optional | - | Double getLength() | setLength(Double length) |
| `Weight` | `Double` | Optional | - | Double getWeight() | setWeight(Double weight) |
| `Stackable` | `Boolean` | Optional | - | Boolean getStackable() | setStackable(Boolean stackable) |

## Example

```java
import localhost59618.models.NavixRateLineItem;

NavixRateLineItem navixRateLineItem = new NavixRateLineItem.Builder()
    .description("description4")
    .handlingUnit("handlingUnit6")
    .handlingUnitCode("handlingUnitCode8")
    .handlingUnitCount(4.52D)
    .weightUnit("weightUnit8")
    .build();
```

