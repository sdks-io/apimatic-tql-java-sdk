# Invoices

Submit, search, and query factoring company invoices. An invoice references a TQL load and includes carrier information, stop details, line-item charges, and reference numbers. Documents are submitted separately via the Documents endpoints.

```java
InvoicesApi invoicesApi = client.getInvoicesApi();
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)


# Submit Invoice

Submit a factoring company invoice against a TQL load. The request must include the TQL load number, the factoring company's invoice number, carrier details, at least two stops (origin and destination), one or more charges, and at least one reference number.

The invoice is accepted asynchronously — a `202 Accepted` response is returned immediately with the generated invoice ID. Use `GET /api/invoices/{invoiceNumber}` to poll for processing completion and to retrieve any exceptions.

```java
CompletableFuture<ApiResponse<SubmitInvoiceResponse>> submitInvoiceAsync(
    final SubmitInvoiceRequest body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | The factoring company invoice payload including TQL load number, factoring company invoice number, carrier information, stops, charges, reference numbers, and operational dates. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Invoice accepted for asynchronous processing. Returns the invoice number and a `receivedAt` timestamp.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```java
SubmitInvoiceRequest body = new SubmitInvoiceRequest.Builder(
    "LD-2026-00142",
    "FC-INV-2026-00987",
    CarrierInput2.fromCarrierInput(
        new CarrierInput.Builder(
            "MC-654321"
        )
        .carrierName("Swift Logistics LLC")
        .dotNumber("7654321")
        .scac("SWFT")
        .build()
    ),
    new FactoringCompanyInput.Builder(
        "OTR Capital",
        "billing@otrcapital.com",
        "+1-770-999-0000"
    )
    .build(),
    Arrays.asList(
        new StopInput.Builder(
            StopType.PU,
            1,
            new Location.Builder()
                .name("Acme Distribution Center")
                .address("4289 Ivy Lane")
                .address2("Suite 200")
                .city("Cincinnati")
                .state("OH")
                .postalCode("45202")
                .country("US")
                .build()
        )
        .build()
    ),
    Arrays.asList(
        new ChargeInput.Builder(
            new ChargeCode.Builder(
                "420",
                "Fuel Surcharge"
            )
            .origin(ChargeCodeOrigin.SAC)
            .build(),
            250D
        )
        .itemId("ITEM-001")
        .currency("USD")
        .externalId("CHG-FUEL-001")
        .build()
    ),
    Arrays.asList(
        new ReferenceNumberInput.Builder(
            ReferenceType.PRO,
            "PRO-20260401-001"
        )
        .build()
    ),
    DateTimeHelper.fromSimpleDate("2026-04-15")
)
.type(InvoiceType.INVOICE)
.carrierInvoiceNumber("CARR-98765")
.invoiceDueDate(DateTimeHelper.fromSimpleDate("2026-05-15"))
.paymentTerms("Net30")
.build();

invoicesApi.submitInvoiceAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsErrorException) {
        ProblemDetailsErrorException problemDetailsErrorException = (ProblemDetailsErrorException) cause;
        problemDetailsErrorException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — the request body is missing required fields or contains invalid data. Review the `detail` field for specifics. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Get Invoice Status

Retrieve the current processing status of a previously submitted invoice. If processing is complete, the response indicates success. If there are outstanding exceptions (missing documents, charge discrepancies, data mismatches, etc.), they are listed in the `exceptions` array.

This endpoint also confirms whether data you submitted has been ingested — if `status` is `Received` or beyond, the data is in the system.

```java
CompletableFuture<ApiResponse<InvoiceStatusResponse>> getInvoiceStatusAsync(
    final String invoiceNumber)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `String` | Template, Required | The factoring company's invoice number (provided when submitting via `POST /api/invoices`). |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```java
String invoiceNumber = "invoiceNumber0";

invoicesApi.getInvoiceStatusAsync(invoiceNumber).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsErrorException) {
        ProblemDetailsErrorException problemDetailsErrorException = (ProblemDetailsErrorException) cause;
        problemDetailsErrorException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Invoice not found — no invoice exists with the specified invoice number. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Search Invoices

Search for invoices using optional filter criteria. Returns a paginated list of invoice summaries including the invoice ID, a direct URI to retrieve full details, the factoring company invoice number, TQL load number, current status, and the last-updated timestamp.

**Scoping:** Results are automatically scoped to invoices submitted by the authenticated factoring company. You will only see invoices where *you* are the factor — you cannot query invoices submitted by other parties.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields. For example, searching with `lastUpdatedAfter = 2026-04-03` **and** `statuses = [Approved, PendingExceptions]` returns invoices updated today that are in *either* `Approved` or `PendingExceptions` status.

This is a synchronous call — results are returned immediately.

```java
CompletableFuture<ApiResponse<InvoiceSearchResponse>> searchInvoicesAsync(
    final InvoiceSearchRequest body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`InvoiceSearchRequest`](../../doc/models/invoice-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. Provide at least `page` and `pageSize` for pagination. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvoiceSearchResponse`](../../doc/models/invoice-search-response.md).

## Example Usage

```java
InvoiceSearchRequest body = new InvoiceSearchRequest.Builder(
    1,
    25
)
.loadNumbers(Arrays.asList(
        "LD-2026-00142",
        "LD-2026-00143"
    ))
.invoiceNumbers(Arrays.asList(
        "FC-INV-2026-00987"
    ))
.statuses(Arrays.asList(
        InvoiceStatus.APPROVED,
        InvoiceStatus.PENDINGEXCEPTIONS
    ))
.carrierNames(Arrays.asList(
        "Swift",
        "Werner"
    ))
.carrierDotNumbers(Arrays.asList(
        "3736800",
        "7654321"
    ))
.carrierMcNumbers(Arrays.asList(
        "MC-654321",
        "MC-123456"
    ))
.lastUpdatedAfter(DateTimeHelper.fromRfc8601DateTime("04/03/2026 00:00:00"))
.lastUpdatedBefore(DateTimeHelper.fromRfc8601DateTime("04/04/2026 00:00:00"))
.receivedAfter(DateTimeHelper.fromRfc8601DateTime("03/01/2026 00:00:00"))
.receivedBefore(DateTimeHelper.fromRfc8601DateTime("04/01/2026 00:00:00"))
.build();

invoicesApi.searchInvoicesAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsErrorException) {
        ProblemDetailsErrorException problemDetailsErrorException = (ProblemDetailsErrorException) cause;
        problemDetailsErrorException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — invalid filter criteria or pagination parameters. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |

