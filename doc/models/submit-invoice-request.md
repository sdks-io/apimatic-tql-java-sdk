
# Submit Invoice Request

## Structure

`SubmitInvoiceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `CarrierInvoiceNumber` | `String` | Optional | - | String getCarrierInvoiceNumber() | setCarrierInvoiceNumber(String carrierInvoiceNumber) |
| `Charges` | [`List<Charge>`](../../doc/models/charge.md) | Optional | - | List<Charge> getCharges() | setCharges(List<Charge> charges) |
| `FactoringCompany` | [`FactoringCompany`](../../doc/models/factoring-company.md) | Optional | - | FactoringCompany getFactoringCompany() | setFactoringCompany(FactoringCompany factoringCompany) |
| `InvoiceDate` | `LocalDate` | Optional | - | LocalDate getInvoiceDate() | setInvoiceDate(LocalDate invoiceDate) |
| `InvoiceDueDate` | `LocalDate` | Optional | - | LocalDate getInvoiceDueDate() | setInvoiceDueDate(LocalDate invoiceDueDate) |
| `InvoiceNumber` | `String` | Optional | - | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `Items` | [`List<LineItem>`](../../doc/models/line-item.md) | Optional | - | List<LineItem> getItems() | setItems(List<LineItem> items) |
| `LoadNumber` | `String` | Optional | - | String getLoadNumber() | setLoadNumber(String loadNumber) |
| `PaymentTerms` | `String` | Optional | - | String getPaymentTerms() | setPaymentTerms(String paymentTerms) |
| `ReferenceNumbers` | [`List<ReferenceNumber>`](../../doc/models/reference-number.md) | Optional | - | List<ReferenceNumber> getReferenceNumbers() | setReferenceNumbers(List<ReferenceNumber> referenceNumbers) |
| `Stops` | [`List<Stop>`](../../doc/models/stop.md) | Optional | - | List<Stop> getStops() | setStops(List<Stop> stops) |
| `Type` | `Integer` | Optional | - | Integer getType() | setType(Integer type) |

## Example

```java
import java.util.Arrays;
import localhost59618.DateTimeHelper;
import localhost59618.models.Carrier;
import localhost59618.models.Charge;
import localhost59618.models.ChargeCode;
import localhost59618.models.FactoringCompany;
import localhost59618.models.SubmitInvoiceRequest;

SubmitInvoiceRequest submitInvoiceRequest = new SubmitInvoiceRequest.Builder()
    .carrier(new Carrier.Builder()
        .carrierName("carrierName0")
        .dotNumber("dotNumber6")
        .mcNumber("mcNumber0")
        .scac("scac2")
        .build())
    .carrierInvoiceNumber("carrierInvoiceNumber2")
    .charges(Arrays.asList(
        new Charge.Builder()
            .amount(72.98D)
            .chargeCode(new ChargeCode.Builder()
                .description("description6")
                .origin(182)
                .value("value8")
                .build())
            .currency("currency6")
            .externalId("externalId8")
            .itemId("itemId2")
            .build(),
        new Charge.Builder()
            .amount(72.98D)
            .chargeCode(new ChargeCode.Builder()
                .description("description6")
                .origin(182)
                .value("value8")
                .build())
            .currency("currency6")
            .externalId("externalId8")
            .itemId("itemId2")
            .build(),
        new Charge.Builder()
            .amount(72.98D)
            .chargeCode(new ChargeCode.Builder()
                .description("description6")
                .origin(182)
                .value("value8")
                .build())
            .currency("currency6")
            .externalId("externalId8")
            .itemId("itemId2")
            .build()
    ))
    .factoringCompany(new FactoringCompany.Builder()
        .companyName("companyName2")
        .email("email6")
        .phone("phone0")
        .build())
    .invoiceDate(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .build();
```

