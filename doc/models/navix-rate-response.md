
# Navix Rate Response

## Structure

`NavixRateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RawResponse` | `String` | Optional | - | String getRawResponse() | setRawResponse(String rawResponse) |
| `RawResponseType` | [`RatingResponseFormat`](../../doc/models/rating-response-format.md) | Optional | - | RatingResponseFormat getRawResponseType() | setRawResponseType(RatingResponseFormat rawResponseType) |
| `VendorCharges` | [`List<NavixRateCharge>`](../../doc/models/navix-rate-charge.md) | Optional | - | List<NavixRateCharge> getVendorCharges() | setVendorCharges(List<NavixRateCharge> vendorCharges) |
| `CustomerCharges` | [`List<NavixRateCharge>`](../../doc/models/navix-rate-charge.md) | Optional | - | List<NavixRateCharge> getCustomerCharges() | setCustomerCharges(List<NavixRateCharge> customerCharges) |

## Example

```java
import java.util.Arrays;
import localhost59618.models.NavixRateCharge;
import localhost59618.models.NavixRateResponse;
import localhost59618.models.RatingResponseFormat;

NavixRateResponse navixRateResponse = new NavixRateResponse.Builder()
    .rawResponse("RawResponse6")
    .rawResponseType(RatingResponseFormat.TEXT)
    .vendorCharges(Arrays.asList(
        new NavixRateCharge.Builder()
            .code("Code4")
            .description("Description8")
            .amount(205.66D)
            .rate(145.06D)
            .quantity(153D)
            .build(),
        new NavixRateCharge.Builder()
            .code("Code4")
            .description("Description8")
            .amount(205.66D)
            .rate(145.06D)
            .quantity(153D)
            .build(),
        new NavixRateCharge.Builder()
            .code("Code4")
            .description("Description8")
            .amount(205.66D)
            .rate(145.06D)
            .quantity(153D)
            .build()
    ))
    .customerCharges(Arrays.asList(
        new NavixRateCharge.Builder()
            .code("Code6")
            .description("Description0")
            .amount(181.98D)
            .rate(121.38D)
            .quantity(129.32D)
            .build()
    ))
    .build();
```

