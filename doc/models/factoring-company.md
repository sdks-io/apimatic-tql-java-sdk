
# Factoring Company

## Structure

`FactoringCompany`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CompanyName` | `String` | Optional | - | String getCompanyName() | setCompanyName(String companyName) |
| `Email` | `String` | Optional | - | String getEmail() | setEmail(String email) |
| `Phone` | `String` | Optional | - | String getPhone() | setPhone(String phone) |

## Example

```java
import localhost59618.models.FactoringCompany;

FactoringCompany factoringCompany = new FactoringCompany.Builder()
    .companyName("companyName2")
    .email("email6")
    .phone("phone0")
    .build();
```

