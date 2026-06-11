
# Stop Input

A pickup or delivery stop on the shipment route, using [EDI 210](https://www.stedi.com/edi/x12/transaction-set/210) stop type codes.

*This model accepts additional fields of type Object.*

## Structure

`StopInput`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StopType` | [`StopType`](../../doc/models/stop-type.md) | Required | Type of stop. Values align with [EDI 210](https://www.stedi.com/edi/x12/transaction-set/210) stop-off detail codes. | StopType getStopType() | setStopType(StopType stopType) |
| `Sequence` | `int` | Required | 1-based ordering of the stop in the route. | int getSequence() | setSequence(int sequence) |
| `Location` | [`Location`](../../doc/models/location.md) | Required | Physical address of the stop. | Location getLocation() | setLocation(Location location) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "stopType": "PU",
  "sequence": 1,
  "location": {
    "name": "Acme Distribution Center",
    "address": "4289 Ivy Lane",
    "address2": "Suite 200",
    "city": "Cincinnati",
    "state": "OH",
    "postalCode": "45202",
    "country": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

