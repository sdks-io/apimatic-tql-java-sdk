
# Navix Rate Request

## Structure

`NavixRateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Uuid` | `String` | Optional | - | String getUuid() | setUuid(String uuid) |
| `FreightChargeTerms` | `String` | Optional | - | String getFreightChargeTerms() | setFreightChargeTerms(String freightChargeTerms) |
| `ExternalOrderId` | `String` | Optional | - | String getExternalOrderId() | setExternalOrderId(String externalOrderId) |
| `ShipDate` | `LocalDateTime` | Optional | - | LocalDateTime getShipDate() | setShipDate(LocalDateTime shipDate) |
| `DeliveryDate` | `LocalDateTime` | Optional | - | LocalDateTime getDeliveryDate() | setDeliveryDate(LocalDateTime deliveryDate) |
| `Customer` | [`NavixRateCustomer`](../../doc/models/navix-rate-customer.md) | Optional | - | NavixRateCustomer getCustomer() | setCustomer(NavixRateCustomer customer) |
| `Vendor` | [`NavixRateVendor`](../../doc/models/navix-rate-vendor.md) | Optional | - | NavixRateVendor getVendor() | setVendor(NavixRateVendor vendor) |
| `VendorCharges` | [`List<NavixRateRequestedCharge>`](../../doc/models/navix-rate-requested-charge.md) | Optional | - | List<NavixRateRequestedCharge> getVendorCharges() | setVendorCharges(List<NavixRateRequestedCharge> vendorCharges) |
| `Stops` | [`List<NavixRateStop>`](../../doc/models/navix-rate-stop.md) | Optional | - | List<NavixRateStop> getStops() | setStops(List<NavixRateStop> stops) |
| `LineItems` | [`List<NavixRateLineItem>`](../../doc/models/navix-rate-line-item.md) | Optional | - | List<NavixRateLineItem> getLineItems() | setLineItems(List<NavixRateLineItem> lineItems) |

## Example

```java
import localhost59618.DateTimeHelper;
import localhost59618.models.NavixRateRequest;

NavixRateRequest navixRateRequest = new NavixRateRequest.Builder()
    .uuid("uuid6")
    .freightChargeTerms("freightChargeTerms0")
    .externalOrderId("externalOrderId0")
    .shipDate(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .deliveryDate(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .build();
```

