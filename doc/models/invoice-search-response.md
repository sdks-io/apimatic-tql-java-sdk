
# Invoice Search Response

Paginated list of invoice search results.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceSearchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Page` | `Integer` | Optional | Current page number. | Integer getPage() | setPage(Integer page) |
| `PageSize` | `Integer` | Optional | Number of results per page. | Integer getPageSize() | setPageSize(Integer pageSize) |
| `TotalCount` | `Integer` | Optional | Total number of invoices matching the search criteria. | Integer getTotalCount() | setTotalCount(Integer totalCount) |
| `TotalPages` | `Integer` | Optional | Total number of pages. | Integer getTotalPages() | setTotalPages(Integer totalPages) |
| `Results` | [`List<Invoice>`](../../doc/models/invoice.md) | Optional | Invoices matching the search criteria for this page. | List<Invoice> getResults() | setResults(List<Invoice> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "totalCount": 142,
  "totalPages": 6,
  "results": [
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

