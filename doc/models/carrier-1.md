
# Carrier 1

Carrier that was assigned/unassigned.

*This model accepts additional fields of type Object.*

## Structure

`Carrier1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierName` | `String` | Optional | - | String getCarrierName() | setCarrierName(String carrierName) |
| `McNumber` | `String` | Optional | - | String getMcNumber() | setMcNumber(String mcNumber) |
| `DotNumber` | `String` | Optional | - | String getDotNumber() | setDotNumber(String dotNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

