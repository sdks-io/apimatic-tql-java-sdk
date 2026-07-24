# Documents

```java
DocumentsApi documentsApi = client.getDocumentsApi();
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

```java
CompletableFuture<ApiResponse<UploadResponse>> uploadDocumentAsync(
    final String xTenantId,
    final Object body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | `Object` | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

documentsApi.uploadDocumentAsync(xTenantId, body, null).thenAccept(result -> {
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Upload Document Base 64

```java
CompletableFuture<ApiResponse<UploadResponse>> uploadDocumentBase64Async(
    final String xTenantId,
    final UploadRequest body,
    final String apiVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`UploadRequest`](../../doc/models/upload-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `String` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```java
String xTenantId = "X-Tenant-Id8";
UploadRequest body = new UploadRequest.Builder()
    .build();


documentsApi.uploadDocumentBase64Async(xTenantId, body, null).thenAccept(result -> {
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

