# Invoices

```java
InvoicesApi invoicesApi = client.getInvoicesApi();
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)


# Submit Invoice

```java
CompletableFuture<ApiResponse<SubmitInvoiceResponse>> submitInvoiceAsync(
    final String xTenantId,
    final SubmitInvoiceRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**202**: Invoice accepted for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
SubmitInvoiceRequest body = new SubmitInvoiceRequest.Builder()
    .build();


invoicesApi.submitInvoiceAsync(xTenantId, body, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsException) {
        ProblemDetailsException problemDetailsException = (ProblemDetailsException) cause;
        problemDetailsException.printStackTrace();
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
| 400 | The request body is missing required fields or contains invalid data. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Search Invoices

```java
CompletableFuture<ApiResponse<SearchResponse>> searchInvoicesAsync(
    final String xTenantId,
    final SearchRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SearchRequest`](../../doc/models/search-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
SearchRequest body = new SearchRequest.Builder()
    .build();


invoicesApi.searchInvoicesAsync(xTenantId, body, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsException) {
        ProblemDetailsException problemDetailsException = (ProblemDetailsException) cause;
        problemDetailsException.printStackTrace();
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
| 400 | Invalid filter criteria or pagination parameters. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Get Invoice Status

```java
CompletableFuture<ApiResponse<InvoiceStatusResponse>> getInvoiceStatusAsync(
    final String invoiceNumber,
    final String xTenantId,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `String` | Template, Required | The factoring company's invoice number. |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```java
String invoiceNumber = "invoiceNumber0";
String xTenantId = "X-Tenant-Id8";

invoicesApi.getInvoiceStatusAsync(invoiceNumber, xTenantId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemDetailsException) {
        ProblemDetailsException problemDetailsException = (ProblemDetailsException) cause;
        problemDetailsException.printStackTrace();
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
| 404 | No invoice exists with the specified invoice number. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

