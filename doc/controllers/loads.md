# Loads

Look up and search for TQL loads. Use these endpoints to verify that a load exists in TQL's system before submitting an invoice, or to retrieve basic load details such as carrier, status, and shipment dates.

```java
LoadsApi loadsApi = client.getLoadsApi();
```

## Class Name

`LoadsApi`

## Methods

* [Get Load](../../doc/controllers/loads.md#get-load)
* [Search Loads](../../doc/controllers/loads.md#search-loads)


# Get Load

Retrieve basic details for a TQL load by its load number. Use this to verify a load exists in TQL's system and to confirm carrier assignment, load status, and shipment dates before submitting an invoice.

```java
CompletableFuture<ApiResponse<LoadDetail>> getLoadAsync(
    final String loadNumber)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `String` | Template, Required | The TQL load number. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LoadDetail`](../../doc/models/load-detail.md).

## Example Usage

```java
String loadNumber = "LD-2026-00142";

loadsApi.getLoadAsync(loadNumber).thenAccept(result -> {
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
| 404 | Load not found — no load exists with the specified load number. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Search Loads

Search for TQL loads using optional filter criteria. Returns a paginated list of load summaries. Use this to find loads by carrier, date range, or status.

**Scoping:** Results are scoped to loads where the authenticated factoring company's assigned carriers are the carrier on the load.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields.

```java
CompletableFuture<ApiResponse<LoadSearchResponse>> searchLoadsAsync(
    final LoadSearchRequest body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoadSearchRequest`](../../doc/models/load-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LoadSearchResponse`](../../doc/models/load-search-response.md).

## Example Usage

```java
LoadSearchRequest body = new LoadSearchRequest.Builder(
    1,
    25
)
.loadNumbers(Arrays.asList(
        "LD-2026-00142",
        "LD-2026-00143"
    ))
.proNumbers(Arrays.asList(
        "PRO-20260401-001"
    ))
.bolNumbers(Arrays.asList(
        "BOL-88421"
    ))
.statuses(Arrays.asList(
        LoadStatus.INTRANSIT,
        LoadStatus.DELIVERED
    ))
.carrierDotNumbers(Arrays.asList(
        "7654321"
    ))
.carrierMcNumbers(Arrays.asList(
        "MC-654321"
    ))
.shipDateAfter(DateTimeHelper.fromSimpleDate("2026-04-01"))
.shipDateBefore(DateTimeHelper.fromSimpleDate("2026-04-30"))
.deliveryDateAfter(DateTimeHelper.fromSimpleDate("2026-04-01"))
.deliveryDateBefore(DateTimeHelper.fromSimpleDate("2026-04-30"))
.build();

loadsApi.searchLoadsAsync(body).thenAccept(result -> {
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

