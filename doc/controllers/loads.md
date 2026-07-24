# Loads

```java
LoadsApi loadsApi = client.getLoadsApi();
```

## Class Name

`LoadsApi`

## Methods

* [Search Loads](../../doc/controllers/loads.md#search-loads)
* [Get Load](../../doc/controllers/loads.md#get-load)


# Search Loads

```java
CompletableFuture<ApiResponse<SearchResponse>> searchLoadsAsync(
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

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
SearchRequest body = new SearchRequest.Builder()
    .build();


loadsApi.searchLoadsAsync(xTenantId, body, null).thenAccept(result -> {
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


# Get Load

```java
CompletableFuture<ApiResponse<LoadResponse>> getLoadAsync(
    final String loadNumber,
    final String xTenantId,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `String` | Template, Required | The TQL load number. |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LoadResponse`](../../doc/models/load-response.md).

## Example Usage

```java
String loadNumber = "loadNumber4";
String xTenantId = "X-Tenant-Id8";

loadsApi.getLoadAsync(loadNumber, xTenantId, null).thenAccept(result -> {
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
| 404 | No load exists with the specified load number. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

