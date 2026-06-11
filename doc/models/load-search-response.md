
# Load Search Response

Paginated list of load search results.

*This model accepts additional fields of type Object.*

## Structure

`LoadSearchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Page` | `Integer` | Optional | Current page number. | Integer getPage() | setPage(Integer page) |
| `PageSize` | `Integer` | Optional | Number of results per page. | Integer getPageSize() | setPageSize(Integer pageSize) |
| `TotalCount` | `Integer` | Optional | Total number of loads matching the search criteria. | Integer getTotalCount() | setTotalCount(Integer totalCount) |
| `TotalPages` | `Integer` | Optional | Total number of pages. | Integer getTotalPages() | setTotalPages(Integer totalPages) |
| `Results` | [`List<LoadDetail>`](../../doc/models/load-detail.md) | Optional | Loads matching the search criteria for this page. | List<LoadDetail> getResults() | setResults(List<LoadDetail> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "totalCount": 48,
  "totalPages": 2,
  "results": [
    {
      "loadNumber": "loadNumber0",
      "proNumber": "proNumber4",
      "bolNumber": "bolNumber6",
      "status": "Delivered",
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
    },
    {
      "loadNumber": "loadNumber0",
      "proNumber": "proNumber4",
      "bolNumber": "bolNumber6",
      "status": "Delivered",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

