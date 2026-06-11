
# Carrier Input 2

Carrier information for the invoiced shipment. At least one of `mcNumber` or `dotNumber` must be provided.

## Class Name

`CarrierInput2`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`CarrierInput`](../../../doc/models/carrier-input.md) | CarrierInput2.fromCarrierInput(CarrierInput carrierInput) |
| [`CarrierInput1`](../../../doc/models/carrier-input-1.md) | CarrierInput2.fromCarrierInput1(CarrierInput1 carrierInput1) |

## CarrierInput

### Initialization Code

#### Example

```java
CarrierInput2.fromCarrierInput(
        new CarrierInput.Builder(
            "MC-654321"
        )
        .carrierName("Swift Logistics LLC")
        .dotNumber("7654321")
        .scac("SWFT")
        .build()
    )
```

## CarrierInput1

### Initialization Code

#### Example

```java
CarrierInput2.fromCarrierInput1(
        new CarrierInput1.Builder(
            "7654321"
        )
        .carrierName("Swift Logistics LLC")
        .mcNumber("MC-654321")
        .scac("SWFT")
        .build()
    )
```

