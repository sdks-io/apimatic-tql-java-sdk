# Assignments

```java
AssignmentsApi assignmentsApi = client.getAssignmentsApi();
```

## Class Name

`AssignmentsApi`


# Assign or Unassign Factoring Company

```java
CompletableFuture<ApiResponse<AssignmentResponse>> assignOrUnassignFactoringCompanyAsync(
    final String xTenantId,
    final AssignmentRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`AssignmentRequest`](../../doc/models/assignment-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**202**: Assignment accepted for processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssignmentResponse`](../../doc/models/assignment-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
AssignmentRequest body = new AssignmentRequest.Builder()
    .build();


assignmentsApi.assignOrUnassignFactoringCompanyAsync(xTenantId, body, null).thenAccept(result -> {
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
| 400 | Missing required fields or invalid data. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

