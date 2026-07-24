
# Search Response

## Structure

`SearchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`PagedResponseOfInvoice`](../../doc/models/paged-response-of-invoice.md) | Optional | - | PagedResponseOfInvoice getData() | setData(PagedResponseOfInvoice data) |
| `Errors` | `List<String>` | Optional | - | List<String> getErrors() | setErrors(List<String> errors) |
| `IsSuccess` | `Boolean` | Optional | - | Boolean getIsSuccess() | setIsSuccess(Boolean isSuccess) |

## Example

```java
import java.util.Arrays;
import java.util.UUID;
import localhost59618.models.Carrier;
import localhost59618.models.Invoice;
import localhost59618.models.InvoiceDocument;
import localhost59618.models.PagedResponseOfInvoice;
import localhost59618.models.SearchResponse;

SearchResponse searchResponse = new SearchResponse.Builder()
    .data(new PagedResponseOfInvoice.Builder()
        .pageNumber(136)
        .pageSize(164)
        .totalCount(24)
        .totalPages(184)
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
                .build()
        ))
        .build())
    .errors(Arrays.asList(
        "errors1",
        "errors2",
        "errors3"
    ))
    .isSuccess(false)
    .build();
```

