
# Load Search Request

Search filters and pagination for querying TQL loads. All filter fields are optional.

*This model accepts additional fields of type Object.*

## Structure

`LoadSearchRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Page` | `int` | Required | 1-based page number.<br><br>**Constraints**: `>= 1` | int getPage() | setPage(int page) |
| `PageSize` | `int` | Required | Number of results per page (max 100).<br><br>**Constraints**: `>= 1`, `<= 100` | int getPageSize() | setPageSize(int pageSize) |
| `LoadNumbers` | `List<String>` | Optional | Filter by one or more TQL load numbers (exact match). | List<String> getLoadNumbers() | setLoadNumbers(List<String> loadNumbers) |
| `ProNumbers` | `List<String>` | Optional | Filter by one or more carrier PRO numbers (exact match). | List<String> getProNumbers() | setProNumbers(List<String> proNumbers) |
| `BolNumbers` | `List<String>` | Optional | Filter by one or more Bill of Lading numbers (exact match). | List<String> getBolNumbers() | setBolNumbers(List<String> bolNumbers) |
| `Statuses` | [`List<LoadStatus>`](../../doc/models/load-status.md) | Optional | Filter by one or more load statuses (OR within the array). | List<LoadStatus> getStatuses() | setStatuses(List<LoadStatus> statuses) |
| `CarrierDotNumbers` | `List<String>` | Optional | Filter by one or more USDOT numbers (exact match). | List<String> getCarrierDotNumbers() | setCarrierDotNumbers(List<String> carrierDotNumbers) |
| `CarrierMcNumbers` | `List<String>` | Optional | Filter by one or more MC numbers (exact match). | List<String> getCarrierMcNumbers() | setCarrierMcNumbers(List<String> carrierMcNumbers) |
| `ShipDateAfter` | `LocalDate` | Optional | Only return loads with a ship date on or after this date. | LocalDate getShipDateAfter() | setShipDateAfter(LocalDate shipDateAfter) |
| `ShipDateBefore` | `LocalDate` | Optional | Only return loads with a ship date before this date. | LocalDate getShipDateBefore() | setShipDateBefore(LocalDate shipDateBefore) |
| `DeliveryDateAfter` | `LocalDate` | Optional | Only return loads with a delivery date on or after this date. | LocalDate getDeliveryDateAfter() | setDeliveryDateAfter(LocalDate deliveryDateAfter) |
| `DeliveryDateBefore` | `LocalDate` | Optional | Only return loads with a delivery date before this date. | LocalDate getDeliveryDateBefore() | setDeliveryDateBefore(LocalDate deliveryDateBefore) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "loadNumbers": [
    "LD-2026-00142",
    "LD-2026-00143"
  ],
  "proNumbers": [
    "PRO-20260401-001"
  ],
  "bolNumbers": [
    "BOL-88421"
  ],
  "statuses": [
    "InTransit",
    "Delivered"
  ],
  "carrierDotNumbers": [
    "7654321"
  ],
  "carrierMcNumbers": [
    "MC-654321"
  ],
  "shipDateAfter": "2026-04-01",
  "shipDateBefore": "2026-04-30",
  "deliveryDateAfter": "2026-04-01",
  "deliveryDateBefore": "2026-04-30",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

