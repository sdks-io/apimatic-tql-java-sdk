# Rating

```java
RatingApi ratingApi = client.getRatingApi();
```

## Class Name

`RatingApi`


# Rate Invoice

```java
CompletableFuture<ApiResponse<NavixRateResponse>> rateInvoiceAsync(
    final String xTenantId,
    final NavixRateRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixRateRequest`](../../doc/models/navix-rate-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**200**: The invoice was rated; the body contains the rated charges.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`NavixRateResponse`](../../doc/models/navix-rate-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
NavixRateRequest body = new NavixRateRequest.Builder()
    .build();


ratingApi.rateInvoiceAsync(xTenantId, body, null).thenAccept(result -> {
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
| 400 | The request body was missing, unparseable, or lacked the invoice/order identifiers. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

