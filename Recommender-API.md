# Recommender API

Core communicates with Recommender System via HTTP requests using API described below.

## Storing product data

Product-related data are stored to RS's storage when the corresponding models are updated in the Core's database. This data include the following models:
* `Attribute`
* `AttributeType`
* `Category`
* `Product`
* `ProductPrice`
* `ProductTranslation`
* `ProductType`
* `ProductVariant`


## Storing feedback data

Feedback data are stored to the RS's storage when the feedback action happens. The actions with the expected content are described below:

### Product added to cart

```
session_id: str
user_id: int | None
product_id: int
product_variant_sku: str
create_at: datetime
```

### Product detail entered

This event represents clicking a link to the product's detail page.

```
session_id: str
user_id: int | None
product_id: int
product_variant_sku: str
recommendation_type: str | None
model_identifier: str | None
model_name: str | None
position: int | None
create_at: datetime
```

Where fields `recommendation_type`, `model_identifier`, `model_name` and `position` are filled if the user clicked a recommended product.

### Product detail left

```
session_id: str
user_id: int | None
product_id: int
product_variant_sku: str
time_spent: float
create_at: datetime
```

### Recommendation viewed

When a recommended product appears on the user's screen, the following information is sent to the RS.

```
session_id: str
user_id: int | None
product_id: int
product_variant_sku: str
recommendation_type: str
model_identifier: str
position: int | None
create_at: datetime
```

### Review

```
id: int
session_id: str
user_id: int
product_id: int
product_variant_sku: str
rating: int
update_at: datetime
create_at: datetime
```

Reviews can be edited, that is why field `update_at` is present. This data is sent when the `Review` model is updated in the Core's database.

### Order

```
token: str
session_id: str
user_id: int | None
product_variants: List[Tuple[str, int]]
create_at: datetime
```

Order is stored to the RS's storage only once it is created, it contains list of product variants - tuples consisting of the product variant's SKU and the quantity ordered.


## Requesting recommendations

Recommendations for different situations differ in the data sent with the request. The formats used are described below.

### Homepage

```
session_id: str
user_id: int | None
```

### Category list

```
session_id: str
user_id: int | None
category_id: int
```

### Product detail

```
session_id: str
user_id: int | None
variant: str
```

Field `variant` contains the SKU of the displayed product variant.

### Cart

```
session_id: str
user_id: int | None
variants_in_cart: List[str]
```

Field `variants_in_cart` contains the SKUs of the product variants in the cart.

## Providing recommendations

Recommendations provided by the RS is an ordered list of product variant SKUs.
