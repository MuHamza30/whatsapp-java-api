
# Action 14

## Structure

`Action14`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Parameters` | [`Parameters8`](../../doc/models/parameters-8.md) | Required | - | Parameters8 getParameters() | setParameters(Parameters8 parameters) |

## Example (as JSON)

```json
{
  "name": "review_and_pay",
  "parameters": {
    "reference_id": "unique-reference-id",
    "type": "digital-goods",
    "payment_type": "upi",
    "payment_configuration": "my-payment-config-name",
    "currency": "INR",
    "total_amount": {
      "value": 1100,
      "offset": 100
    },
    "order": {
      "status": "pending",
      "items": [
        {
          "retailer_id": "1234567",
          "name": "bread",
          "amount": {
            "value": 1500,
            "offset": 100
          },
          "sale_amount": {
            "value": 1000,
            "offset": 100
          },
          "quantity": 1
        }
      ],
      "subtotal": {
        "value": 1000,
        "offset": 100
      },
      "tax": {
        "value": 100,
        "offset": 100,
        "description": "optional_text"
      },
      "shipping": {
        "value": 100,
        "offset": 100,
        "description": "optional_text"
      },
      "discount": {
        "value": 100,
        "offset": 100,
        "description": "optional_text",
        "discount_program_name": "optional_text"
      }
    }
  }
}
```

