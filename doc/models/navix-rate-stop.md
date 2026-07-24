
# Navix Rate Stop

## Structure

`NavixRateStop`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Optional | - | String getType() | setType(String type) |
| `City` | `String` | Optional | - | String getCity() | setCity(String city) |
| `StateCode` | `String` | Optional | - | String getStateCode() | setStateCode(String stateCode) |
| `Zip` | `String` | Optional | - | String getZip() | setZip(String zip) |
| `CountryCode` | `String` | Optional | - | String getCountryCode() | setCountryCode(String countryCode) |

## Example

```java
import localhost59618.models.NavixRateStop;

NavixRateStop navixRateStop = new NavixRateStop.Builder()
    .type("type6")
    .city("city4")
    .stateCode("stateCode4")
    .zip("zip8")
    .countryCode("countryCode0")
    .build();
```

