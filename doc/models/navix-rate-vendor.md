
# Navix Rate Vendor

*This model accepts additional fields of type Object.*

## Structure

`NavixRateVendor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ExternalId` | `String` | Optional | - | String getExternalId() | setExternalId(String externalId) |
| `Scac` | `String` | Optional | - | String getScac() | setScac(String scac) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import localhost59618.ApiHelper;
import localhost59618.models.NavixRateVendor;

NavixRateVendor navixRateVendor = new NavixRateVendor.Builder()
    .externalId("externalId0")
    .scac("SCAC8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

