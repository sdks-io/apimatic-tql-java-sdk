
# Navix Webhook Request

## Structure

`NavixWebhookRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `UUID` | Optional | - | UUID getId() | setId(UUID id) |
| `Type` | [`NavixWebhookEventType`](../../doc/models/navix-webhook-event-type.md) | Optional | - | NavixWebhookEventType getType() | setType(NavixWebhookEventType type) |
| `Time` | `LocalDateTime` | Optional | - | LocalDateTime getTime() | setTime(LocalDateTime time) |
| `Data` | `String` | Optional | - | String getData() | setData(String data) |

## Example

```java
import java.util.UUID;
import localhost59618.DateTimeHelper;
import localhost59618.models.NavixWebhookEventType;
import localhost59618.models.NavixWebhookRequest;

NavixWebhookRequest navixWebhookRequest = new NavixWebhookRequest.Builder()
    .id(UUID.fromString("00000a38-0000-0000-0000-000000000000"))
    .type(NavixWebhookEventType.INVOICE_CREATED)
    .time(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .data("data6")
    .build();
```

