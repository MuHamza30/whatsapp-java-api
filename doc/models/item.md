
# Item

## Structure

`Item`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RetailerId` | `String` | Required | - | String getRetailerId() | setRetailerId(String retailerId) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Amount` | [`Amount`](../../doc/models/amount.md) | Required | - | Amount getAmount() | setAmount(Amount amount) |
| `SaleAmount` | [`SaleAmount`](../../doc/models/sale-amount.md) | Required | - | SaleAmount getSaleAmount() | setSaleAmount(SaleAmount saleAmount) |
| `Quantity` | `int` | Required | - | int getQuantity() | setQuantity(int quantity) |

## Example (as JSON)

```json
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
```

