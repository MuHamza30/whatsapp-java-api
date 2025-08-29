
# Order Details

## Structure

`OrderDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Header` | [`Header7`](../../doc/models/header-7.md) | Required | - | Header7 getHeader() | setHeader(Header7 header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action12`](../../doc/models/action-12.md) | Required | - | Action12 getAction() | setAction(Action12 action) |

## Example (as JSON)

```json
{
  "header": {
    "type": "image",
    "image": {
      "link": "http(s)://the-url",
      "provider": {
        "name": "provider-name"
      }
    }
  },
  "body": {
    "text": "your-text-body-content"
  },
  "footer": {
    "text": "your-text-footer-content"
  },
  "action": {
    "reference_id": "unique-reference-id",
    "type": "digital-goods",
    "payment_type": "p2m-lite:stripe",
    "payment_configuration": "my-payment-config-name",
    "currency": "SGD",
    "total_amount": {
      "value": 1000,
      "offset": 100
    },
    "order": {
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
  }
}
```

