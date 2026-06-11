
# Load Detail

Basic details of a TQL load.

*This model accepts additional fields of type Object.*

## Structure

`LoadDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LoadNumber` | `String` | Optional | The TQL load number. | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `ProNumber` | `String` | Optional | Carrier's PRO (progressive) number, if available. | String getProNumber() | setProNumber(String proNumber) |
| `BolNumber` | `String` | Optional | Bill of Lading number, if available. | String getBolNumber() | setBolNumber(String bolNumber) |
| `Status` | [`LoadStatus`](../../doc/models/load-status.md) | Optional | Current status of a TQL load. | LoadStatus getStatus() | setStatus(LoadStatus status) |
| `Carrier` | [`Carrier2`](../../doc/models/carrier-2.md) | Optional | Carrier assigned to this load. | Carrier2 getCarrier() | setCarrier(Carrier2 carrier) |
| `ShipDate` | `LocalDate` | Optional | Date the load was (or is scheduled to be) picked up. | LocalDate getShipDate() | setShipDate(LocalDate shipDate) |
| `DeliveryDate` | `LocalDate` | Optional | Date the load was (or is scheduled to be) delivered. | LocalDate getDeliveryDate() | setDeliveryDate(LocalDate deliveryDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "loadNumber": "LD-2026-00142",
  "proNumber": "PRO-20260401-001",
  "bolNumber": "BOL-88421",
  "status": "Delivered",
  "shipDate": "2026-04-10",
  "deliveryDate": "2026-04-12",
  "carrier": {
    "carrierName": "carrierName0",
    "mcNumber": "mcNumber0",
    "dotNumber": "dotNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

