
# Location

Physical address of the stop.

*This model accepts additional fields of type Object.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | Facility or company name at this stop. | String getName() | setName(String name) |
| `Address` | `String` | Optional | Street address line 1. | String getAddress() | setAddress(String address) |
| `Address2` | `String` | Optional | Street address line 2 (suite, unit, dock, etc.). | String getAddress2() | setAddress2(String address2) |
| `City` | `String` | Optional | City name. | String getCity() | setCity(String city) |
| `State` | `String` | Optional | Two-letter state/province code. | String getState() | setState(String state) |
| `PostalCode` | `String` | Optional | ZIP or postal code. | String getPostalCode() | setPostalCode(String postalCode) |
| `Country` | `String` | Optional | [ISO 3166-1](https://www.iso.org/iso-3166-country-codes.html) alpha-2 country code.<br><br>**Default**: `"US"` | String getCountry() | setCountry(String country) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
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
}
```

