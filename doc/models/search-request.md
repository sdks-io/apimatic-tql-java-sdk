
# Search Request

## Structure

`SearchRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarrierDotNumbers` | `List<String>` | Optional | - | List<String> getCarrierDotNumbers() | setCarrierDotNumbers(List<String> carrierDotNumbers) |
| `CarrierMcNumbers` | `List<String>` | Optional | - | List<String> getCarrierMcNumbers() | setCarrierMcNumbers(List<String> carrierMcNumbers) |
| `CarrierNames` | `List<String>` | Optional | - | List<String> getCarrierNames() | setCarrierNames(List<String> carrierNames) |
| `InvoiceNumbers` | `List<String>` | Optional | - | List<String> getInvoiceNumbers() | setInvoiceNumbers(List<String> invoiceNumbers) |
| `LastUpdatedAfter` | `LocalDateTime` | Optional | - | LocalDateTime getLastUpdatedAfter() | setLastUpdatedAfter(LocalDateTime lastUpdatedAfter) |
| `LastUpdatedBefore` | `LocalDateTime` | Optional | - | LocalDateTime getLastUpdatedBefore() | setLastUpdatedBefore(LocalDateTime lastUpdatedBefore) |
| `LoadNumbers` | `List<String>` | Optional | - | List<String> getLoadNumbers() | setLoadNumbers(List<String> loadNumbers) |
| `Page` | `Integer` | Optional | - | Integer getPage() | setPage(Integer page) |
| `PageSize` | `Integer` | Optional | - | Integer getPageSize() | setPageSize(Integer pageSize) |
| `ReceivedAfter` | `LocalDateTime` | Optional | - | LocalDateTime getReceivedAfter() | setReceivedAfter(LocalDateTime receivedAfter) |
| `ReceivedBefore` | `LocalDateTime` | Optional | - | LocalDateTime getReceivedBefore() | setReceivedBefore(LocalDateTime receivedBefore) |
| `Statuses` | `List<Integer>` | Optional | - | List<Integer> getStatuses() | setStatuses(List<Integer> statuses) |

## Example

```java
import java.util.Arrays;
import localhost59618.DateTimeHelper;
import localhost59618.models.SearchRequest;

SearchRequest searchRequest = new SearchRequest.Builder()
    .carrierDotNumbers(Arrays.asList(
        "carrierDotNumbers1"
    ))
    .carrierMcNumbers(Arrays.asList(
        "carrierMcNumbers2"
    ))
    .carrierNames(Arrays.asList(
        "carrierNames8",
        "carrierNames9",
        "carrierNames0"
    ))
    .invoiceNumbers(Arrays.asList(
        "invoiceNumbers2",
        "invoiceNumbers3"
    ))
    .lastUpdatedAfter(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .build();
```

