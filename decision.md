## Project Decisions

### [13th August 2025](https://github.com/VittorioDeMarzi/hero-beans/wiki/13th-August-2025)
- **Project Goals**: Deliver a complete, working solution with clear team communication and testable code
- **Codebase Approach**: Build from scratch, potentially reusing reviewed components from previous projects
- **Pagination**: per page have 10 products **maximum**
- **Vision**: Build an online store dedicated exclusively to high-quality Fair Trade coffee Target Audience
- **User**: Coffee lovers aged who care about quality and ethical sourcing.Environmentally conscious consumers who prefer sustainable and fair trade products.
- **Business Goal**: 

---
### Entities
#### CoffeeItem 
```kotlin
class CoffeeItem (
  id: Long,
  name: String,
  description: String,
  sweetness: SweetName,
  acidity: AcidityEnum,
  taste: String,
  origin: OriginEnum,
  processingMethos: MethodEnum,
  options: List<SizeOption>,
  price: Bigdecimal?,
  isAvailable: Boolean,
  roastLevel: RoastEnum,

  createdAt: LocalDateTime,
  updatedAt: LocalDateTime,
)
```

#### Option
```kotlin
class Option(
  id: Long,
  name: String,
  size: SizeEnum,
  quantity: Int,
  rate: ?,
  product: Product,
  lowStock: String?,

  updatedAt: LocalDateTime,
)
```

#### Bundle
```kotlin
class Bundle (
  id: Long,
  name: String,
  coffeeItems: List<Long>,
  discountPercentage: Double,
  isActive: Boolean
)
```