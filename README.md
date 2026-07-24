
# Getting Started with Freight Financials — Webhook Ingestion API

## Introduction

Receives real-time event callbacks from freight audit providers (currently [Navix](https://www.navix.io)) and publishes them to Kafka for downstream processing.

### Request Flow

```
Navix ──POST──▶ APIM ──validates key, stamps X-Tenant-Id──▶ Webhooks API ──publishes──▶ Kafka
```

1. **Navix** fires an HTTP callback when an event occurs (invoice created, dispute updated, etc.).
2. **Azure API Management (APIM)** authenticates the caller via subscription key or OAuth client credentials, then forwards the request with an `X-Tenant-Id` header identifying the tenant.
3. **This service** validates the tenant header, deserializes the Navix payload, maps it to a provider-agnostic domain event, and publishes it to a Kafka topic.
4. **Downstream consumers** (the Events function app) process the domain events asynchronously.

### Authentication

This API does **not** use Entra ID / OAuth for inbound requests. Authentication is handled at the APIM layer.

All requests must include the **`X-Tenant-Id`** header. Requests without this header receive a `401 Unauthorized` response.

When testing from Swagger UI, click the **Authorize** button and enter your tenant identifier in the `X-Tenant-Id` field.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-tql-sdk</artifactId>
  <version>0.0.2</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-tql-sdk/0.0.2

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |

The API client can be initialized as follows:

```java
import localhost59618.FreightFinancialsWebhookIngestionApiClient;
import localhost59618.exceptions.ApiException;
import localhost59618.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        FreightFinancialsWebhookIngestionApiClient client = new FreightFinancialsWebhookIngestionApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .build();

    }
}
```

## List of APIs

* [Assignments](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/assignments.md)
* [Documents](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/documents.md)
* [Freight Audit](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/freight-audit.md)
* [Invoices](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/invoices.md)
* [Loads](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/loads.md)
* [Rating](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/controllers/rating.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-tql-java-sdk/tree/0.0.2/doc/date-time-helper.md)

