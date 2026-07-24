
# Invoice Document

## Structure

`InvoiceDocument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DocumentId` | `UUID` | Optional | - | UUID getDocumentId() | setDocumentId(UUID documentId) |
| `DocumentType` | `Integer` | Optional | - | Integer getDocumentType() | setDocumentType(Integer documentType) |

## Example

```java
import java.util.UUID;
import localhost59618.models.InvoiceDocument;

InvoiceDocument invoiceDocument = new InvoiceDocument.Builder()
    .documentId(UUID.fromString("00000fde-0000-0000-0000-000000000000"))
    .documentType(238)
    .build();
```

