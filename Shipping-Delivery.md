# Shipping & Delivery

- for now, we only deliver in Berlin and we have standard DHL prices
- we are planning to expand Germany-wide
- to plan ahead, we use postal code detection to check if shipment fee is Berlin wide or Germany wide

## How to Add Shipping Fees in Stripe
- Calculates `items_total` + `shipping_fee`
- sends to PaymentIntent

## Where to Show Shipping Cost
- Cart page → show estimated shipping before checkout.
  - `Cart() { `fun calculateShippingFee()` }`
- Checkout page → final shipping fee after address is entered.
  - `Order() { `fun calculateShippingFee()` }`
- Order confirmation → `OrderConfirmationResponse`:
  - Coffee subtotal
  - Shipping fee
  - Total

`data class Address(
    val street: String,
    val postalCode: String,
    val city: String,
    val countryCode: String
)`

`fun isBerlin(address: Address): Boolean {
    return address.city.equals("Berlin", ignoreCase = true) ||
           address.postalCode.startsWith("10") ||  // Berlin postcodes start with 10xxx or 12xxx
           address.postalCode.startsWith("12")
}`

`fun calculateTotalAmount(itemTotalCents: Long, address: Address): Long {
    val berlinFee = 300L   // €3.00
    val germanyFee = 590L  // €5.90

    val shippingFee = if (isBerlin(address)) berlinFee else germanyFee
    return itemTotalCents + shippingFee
}`
