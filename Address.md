- multiple addresses per member, but limit in business rules to 5
- let the Order choose which address is used for billing/shipping
- use snapshots in Orders to preserve history

e.g.:
```
@Entity
class Order(
    @Embedded val shippingAddress: AddressSnapshot,
    @Embedded val billingAddress: AddressSnapshot,
    @Id @GeneratedValue val id: Long,
)

// snapshot
@Embeddable
class AddressSnapshot(
    val street: String,
    val city: String,
    val zip: String,
    val country: String
)
```