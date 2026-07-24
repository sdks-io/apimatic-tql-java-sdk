
# Stop

## Structure

`Stop`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Location` | [`Address`](../../doc/models/address.md) | Optional | - | Address getLocation() | setLocation(Address location) |
| `Sequence` | `Integer` | Optional | - | Integer getSequence() | setSequence(Integer sequence) |
| `StopType` | `Integer` | Optional | - | Integer getStopType() | setStopType(Integer stopType) |

## Example

```java
import localhost59618.models.Address;
import localhost59618.models.Stop;

Stop stop = new Stop.Builder()
    .location(new Address.Builder()
        .city("city6")
        .country("country8")
        .line1("line16")
        .line2("line28")
        .name("name4")
        .build())
    .sequence(210)
    .stopType(82)
    .build();
```

