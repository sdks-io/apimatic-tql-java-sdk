
# Invoice

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `Documents` | [`List<InvoiceDocument>`](../../doc/models/invoice-document.md) | Optional | - | List<InvoiceDocument> getDocuments() | setDocuments(List<InvoiceDocument> documents) |
| `FactoringCompanyId` | `String` | Optional | - | String getFactoringCompanyId() | setFactoringCompanyId(String factoringCompanyId) |
| `FactoringCompanyName` | `String` | Optional | - | String getFactoringCompanyName() | setFactoringCompanyName(String factoringCompanyName) |
| `HasClaim` | `Boolean` | Optional | - | Boolean getHasClaim() | setHasClaim(Boolean hasClaim) |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `LastUpdatedAt` | `LocalDateTime` | Optional | - | LocalDateTime getLastUpdatedAt() | setLastUpdatedAt(LocalDateTime lastUpdatedAt) |
| `Load` | [`LoadSlim`](../../doc/models/load-slim.md) | Optional | - | LoadSlim getLoad() | setLoad(LoadSlim load) |
| `Payment` | [`Payment`](../../doc/models/payment.md) | Optional | - | Payment getPayment() | setPayment(Payment payment) |
| `Status` | `Integer` | Optional | - | Integer getStatus() | setStatus(Integer status) |
| `SubmittedAt` | `LocalDateTime` | Optional | - | LocalDateTime getSubmittedAt() | setSubmittedAt(LocalDateTime submittedAt) |
| `Uri` | `String` | Optional | - | String getUri() | setUri(String uri) |

## Example

```java
import java.util.Arrays;
import java.util.UUID;
import localhost59618.models.Carrier;
import localhost59618.models.Invoice;
import localhost59618.models.InvoiceDocument;

Invoice invoice = new Invoice.Builder()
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
            .build(),
        new InvoiceDocument.Builder()
            .documentId(UUID.fromString("00000c0a-0000-0000-0000-000000000000"))
            .documentType(26)
            .build()
    ))
    .factoringCompanyId("factoringCompanyId2")
    .factoringCompanyName("factoringCompanyName8")
    .hasClaim(false)
    .build();
```

