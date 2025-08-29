
# Order

## Structure

`Order`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `Items` | [`List<Item>`](../../doc/models/item.md) | Required | - | List<Item> getItems() | setItems(List<Item> items) |
| `Subtotal` | [`Subtotal`](../../doc/models/subtotal.md) | Required | - | Subtotal getSubtotal() | setSubtotal(Subtotal subtotal) |
| `Tax` | [`Tax`](../../doc/models/tax.md) | Required | - | Tax getTax() | setTax(Tax tax) |
| `Shipping` | [`Shipping`](../../doc/models/shipping.md) | Required | - | Shipping getShipping() | setShipping(Shipping shipping) |
| `Discount` | [`Discount`](../../doc/models/discount.md) | Required | - | Discount getDiscount() | setDiscount(Discount discount) |
| `CatalogId` | `String` | Required | - | String getCatalogId() | setCatalogId(String catalogId) |
| `Expiration` | [`Expiration`](../../doc/models/expiration.md) | Required | - | Expiration getExpiration() | setExpiration(Expiration expiration) |

## Example (as JSON)

```json
{
  "status": "pending",
  "items": [
    {
      "retailer_id": "1234567",
      "name": "bread",
      "amount": {
        "value": 10000,
        "offset": 100
      },
      "sale_amount": {
        "value": 100,
        "offset": 100
      },
      "quantity": 1
    }
  ],
  "subtotal": {
    "value": 20000,
    "offset": 100
  },
  "tax": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text"
  },
  "shipping": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text"
  },
  "discount": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text",
    "discount_program_name": "optional_text"
  },
  "catalog_id": "optional-catalog_id",
  "expiration": {
    "timestamp": "utc_timestamp_in_seconds",
    "description": "cancellation-explanation"
  }
}
```

