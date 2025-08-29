
# Interactive 12

## Structure

`Interactive12`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header8`](../../doc/models/header-8.md) | Required | - | Header8 getHeader() | setHeader(Header8 header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action14`](../../doc/models/action-14.md) | Required | - | Action14 getAction() | setAction(Action14 action) |

## Example (as JSON)

```json
{
  "type": "order_details",
  "header": {
    "type": "image",
    "image": {
      "link": "https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Home_made_sour_dough_bread.jpg/640px-Home_made_sour_dough_bread.jpg"
    }
  },
  "body": {
    "text": "your-text-body-content"
  },
  "footer": {
    "text": "your-text-footer-content"
  },
  "action": {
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
}
```

