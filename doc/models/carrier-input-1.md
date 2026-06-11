
# Carrier Input 1

*This model accepts additional fields of type Object.*

## Structure

`CarrierInput1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierName` | `String` | Optional | Legal or DBA name of the carrier. | String getCarrierName() | setCarrierName(String carrierName) |
| `McNumber` | `String` | Optional | Motor Carrier (MC) number issued by [FMCSA](https://www.fmcsa.dot.gov/). | String getMcNumber() | setMcNumber(String mcNumber) |
| `DotNumber` | `String` | Required | USDOT number issued by [FMCSA](https://www.fmcsa.dot.gov/). | String getDotNumber() | setDotNumber(String dotNumber) |
| `Scac` | `String` | Optional | Standard Carrier Alpha Code ([SCAC](https://nmfta.org/registration-listing/scac/)). | String getScac() | setScac(String scac) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "scac": "SWFT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

