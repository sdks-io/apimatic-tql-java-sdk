
# Carrier

Carrier details associated with this invoice.

*This model accepts additional fields of type Object.*

## Structure

`Carrier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | Legal or DBA name of the carrier. | String getName() | setName(String name) |
| `DotNumber` | `String` | Optional | USDOT number. | String getDotNumber() | setDotNumber(String dotNumber) |
| `McNumber` | `String` | Optional | Motor Carrier (MC) number. | String getMcNumber() | setMcNumber(String mcNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "1107 Xpress Logistics Llc (ga)",
  "dotNumber": "3736800",
  "mcNumber": "1321257",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

