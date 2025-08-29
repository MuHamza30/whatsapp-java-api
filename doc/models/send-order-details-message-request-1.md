
# Send Order Details Message Request 1

## Structure

`SendOrderDetailsMessageRequest1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Interactive` | [`Interactive12`](../../doc/models/interactive-12.md) | Required | - | Interactive12 getInteractive() | setInteractive(Interactive12 interactive) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-WA-Phone-Number}}",
  "type": "interactive",
  "interactive": {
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
}
```

