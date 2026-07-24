
# Address

## Structure

`Address`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `City` | `String` | Optional | - | String getCity() | setCity(String city) |
| `Country` | `String` | Optional | - | String getCountry() | setCountry(String country) |
| `Line1` | `String` | Optional | - | String getLine1() | setLine1(String line1) |
| `Line2` | `String` | Optional | - | String getLine2() | setLine2(String line2) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `PostalCode` | `String` | Optional | - | String getPostalCode() | setPostalCode(String postalCode) |
| `State` | `String` | Optional | - | String getState() | setState(String state) |

## Example

```java
import localhost59618.models.Address;

Address address = new Address.Builder()
    .city("city6")
    .country("country0")
    .line1("line18")
    .line2("line20")
    .name("name6")
    .build();
```

