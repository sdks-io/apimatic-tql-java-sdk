# Freight Audit

```java
FreightAuditApi freightAuditApi = client.getFreightAuditApi();
```

## Class Name

`FreightAuditApi`


# Receive Navix Webhook

The catch-all {*path} route parameter allows Navix to target any sub-path
(e.g., /api/v1/FreightAudit/navix, /api/v1/FreightAudit/navix/invoices).
The path value is captured for logging but does not affect processing.

```java
CompletableFuture<ApiResponse<DynamicResponse>> receiveNavixWebhookAsync(
    final String path,
    final String xTenantId,
    final NavixWebhookRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `String` | Template, Required | Optional sub-path captured from the URL (for logging only). |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixWebhookRequest`](../../doc/models/navix-webhook-request.md) | Body, Required | Token to cancel the operation. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**202**: The event was accepted and published for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `DynamicResponse`.

## Example Usage

```java
String path = "path6";
String xTenantId = "X-Tenant-Id8";
NavixWebhookRequest body = new NavixWebhookRequest.Builder()
    .build();


freightAuditApi.receiveNavixWebhookAsync(path, xTenantId, body, null).thenAccept(result -> {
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
| 400 | The request body could not be deserialized into a valid Navix webhook payload. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

