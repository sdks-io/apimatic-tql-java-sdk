
# Invoice Search Request

Search filters and pagination for querying invoices. All filter fields are optional — omit a filter to match all values for that field.

**AND across fields, OR within arrays.** When multiple fields are supplied, all must match (AND). When an array-valued field (like `status`) contains multiple values, a match on *any* value satisfies that field (OR).

*This model accepts additional fields of type Object.*

## Structure

`InvoiceSearchRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Page` | `int` | Required | 1-based page number.<br><br>**Constraints**: `>= 1` | int getPage() | setPage(int page) |
| `PageSize` | `int` | Required | Number of results per page (max 100).<br><br>**Constraints**: `>= 1`, `<= 100` | int getPageSize() | setPageSize(int pageSize) |
| `LoadNumbers` | `List<String>` | Optional | Filter by one or more TQL load numbers (exact match, OR within the array). | List<String> getLoadNumbers() | setLoadNumbers(List<String> loadNumbers) |
| `InvoiceNumbers` | `List<String>` | Optional | Filter by one or more factoring company invoice numbers (exact match, OR within the array). | List<String> getInvoiceNumbers() | setInvoiceNumbers(List<String> invoiceNumbers) |
| `Statuses` | [`List<InvoiceStatus>`](../../doc/models/invoice-status.md) | Optional | Filter by one or more invoice statuses (OR within the array). | List<InvoiceStatus> getStatuses() | setStatuses(List<InvoiceStatus> statuses) |
| `CarrierNames` | `List<String>` | Optional | Filter by one or more carrier names (partial match, OR within the array). | List<String> getCarrierNames() | setCarrierNames(List<String> carrierNames) |
| `CarrierDotNumbers` | `List<String>` | Optional | Filter by one or more USDOT numbers (exact match, OR within the array). | List<String> getCarrierDotNumbers() | setCarrierDotNumbers(List<String> carrierDotNumbers) |
| `CarrierMcNumbers` | `List<String>` | Optional | Filter by one or more Motor Carrier (MC) numbers (exact match, OR within the array). | List<String> getCarrierMcNumbers() | setCarrierMcNumbers(List<String> carrierMcNumbers) |
| `LastUpdatedAfter` | `LocalDateTime` | Optional | Only return invoices whose `lastUpdatedAt` is on or after this UTC timestamp. | LocalDateTime getLastUpdatedAfter() | setLastUpdatedAfter(LocalDateTime lastUpdatedAfter) |
| `LastUpdatedBefore` | `LocalDateTime` | Optional | Only return invoices whose `lastUpdatedAt` is before this UTC timestamp. | LocalDateTime getLastUpdatedBefore() | setLastUpdatedBefore(LocalDateTime lastUpdatedBefore) |
| `ReceivedAfter` | `LocalDateTime` | Optional | Only return invoices received on or after this UTC timestamp. | LocalDateTime getReceivedAfter() | setReceivedAfter(LocalDateTime receivedAfter) |
| `ReceivedBefore` | `LocalDateTime` | Optional | Only return invoices received before this UTC timestamp. | LocalDateTime getReceivedBefore() | setReceivedBefore(LocalDateTime receivedBefore) |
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
  "invoiceNumbers": [
    "FC-INV-2026-00987"
  ],
  "statuses": [
    "Approved",
    "PendingExceptions"
  ],
  "carrierNames": [
    "Swift",
    "Werner"
  ],
  "carrierDotNumbers": [
    "3736800",
    "7654321"
  ],
  "carrierMcNumbers": [
    "MC-654321",
    "MC-123456"
  ],
  "lastUpdatedAfter": "04/03/2026 00:00:00",
  "lastUpdatedBefore": "04/04/2026 00:00:00",
  "receivedAfter": "03/01/2026 00:00:00",
  "receivedBefore": "04/01/2026 00:00:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

