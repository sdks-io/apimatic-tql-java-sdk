
# Load Response Data

*This model accepts additional fields of type Object.*

## Structure

`LoadResponseData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BolNumber` | `String` | Optional | - | String getBolNumber() | setBolNumber(String bolNumber) |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `DeliveryDate` | `LocalDate` | Optional | - | LocalDate getDeliveryDate() | setDeliveryDate(LocalDate deliveryDate) |
| `LoadNumber` | `String` | Optional | - | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `ProNumber` | `String` | Optional | - | String getProNumber() | setProNumber(String proNumber) |
| `ShipDate` | `LocalDate` | Optional | - | LocalDate getShipDate() | setShipDate(LocalDate shipDate) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import java.io.IOException;
import localhost59618.ApiHelper;
import localhost59618.DateTimeHelper;
import localhost59618.models.Carrier;
import localhost59618.models.LoadResponseData;

LoadResponseData loadResponseData = new LoadResponseData.Builder()
    .bolNumber("bolNumber6")
    .carrier(new Carrier.Builder()
        .carrierName("carrierName0")
        .dotNumber("dotNumber6")
        .mcNumber("mcNumber0")
        .scac("scac2")
        .build())
    .deliveryDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .loadNumber("loadNumber0")
    .proNumber("proNumber4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

