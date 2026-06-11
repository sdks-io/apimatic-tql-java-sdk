
# Carrier 2

Carrier assigned to this load.

*This model accepts additional fields of type Object.*

## Structure

`Carrier2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierName` | `String` | Optional | Legal or DBA name of the carrier. | String getCarrierName() | setCarrierName(String carrierName) |
| `McNumber` | `String` | Optional | Motor Carrier (MC) number. | String getMcNumber() | setMcNumber(String mcNumber) |
| `DotNumber` | `String` | Optional | USDOT number. | String getDotNumber() | setDotNumber(String dotNumber) |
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

