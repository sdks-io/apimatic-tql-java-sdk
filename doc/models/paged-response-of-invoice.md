
# Paged Response of Invoice

## Structure

`PagedResponseOfInvoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PageNumber` | `Integer` | Optional | - | Integer getPageNumber() | setPageNumber(Integer pageNumber) |
| `PageSize` | `Integer` | Optional | **Constraints**: `>= 1`, `<= 1000` | Integer getPageSize() | setPageSize(Integer pageSize) |
| `TotalCount` | `Integer` | Optional | - | Integer getTotalCount() | setTotalCount(Integer totalCount) |
| `TotalPages` | `Integer` | Optional | - | Integer getTotalPages() | setTotalPages(Integer totalPages) |
| `Results` | [`List<Invoice>`](../../doc/models/invoice.md) | Optional | - | List<Invoice> getResults() | setResults(List<Invoice> results) |

## Example

```java
import java.util.Arrays;
import java.util.UUID;
import localhost59618.models.Carrier;
import localhost59618.models.Invoice;
import localhost59618.models.InvoiceDocument;
import localhost59618.models.PagedResponseOfInvoice;

PagedResponseOfInvoice pagedResponseOfInvoice = new PagedResponseOfInvoice.Builder()
    .pageNumber(144)
    .pageSize(172)
    .totalCount(32)
    .totalPages(192)
    .results(Arrays.asList(
        new Invoice.Builder()
            .carrier(new Carrier.Builder()
                .carrierName("carrierName0")
                .dotNumber("dotNumber6")
                .mcNumber("mcNumber0")
                .scac("scac2")
                .build())
            .documents(Arrays.asList(
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build(),
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build()
            ))
            .factoringCompanyId("factoringCompanyId2")
            .factoringCompanyName("factoringCompanyName8")
            .hasClaim(false)
            .build(),
        new Invoice.Builder()
            .carrier(new Carrier.Builder()
                .carrierName("carrierName0")
                .dotNumber("dotNumber6")
                .mcNumber("mcNumber0")
                .scac("scac2")
                .build())
            .documents(Arrays.asList(
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build(),
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build()
            ))
            .factoringCompanyId("factoringCompanyId2")
            .factoringCompanyName("factoringCompanyName8")
            .hasClaim(false)
            .build(),
        new Invoice.Builder()
            .carrier(new Carrier.Builder()
                .carrierName("carrierName0")
                .dotNumber("dotNumber6")
                .mcNumber("mcNumber0")
                .scac("scac2")
                .build())
            .documents(Arrays.asList(
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build(),
                new InvoiceDocument.Builder()
                    .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
                    .documentType(26)
                    .build()
            ))
            .factoringCompanyId("factoringCompanyId2")
            .factoringCompanyName("factoringCompanyName8")
            .hasClaim(false)
            .build()
    ))
    .build();
```

