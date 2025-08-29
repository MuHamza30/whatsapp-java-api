
# Send Message Template Media Request

## Structure

`SendMessageTemplateMediaRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Template` | [`Template2`](../../doc/models/template-2.md) | Required | - | Template2 getTemplate() | setTemplate(Template2 template) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "template",
  "template": {
    "name": "template-name",
    "language": {
      "code": "language-and-locale-code"
    },
    "components": [
      {
        "type": "header",
        "parameters": [
          {
            "type": "image",
            "image": {
              "link": "http(s)://the-image-url"
            },
            "text": "text4",
            "currency": {
              "fallback_value": "fallback_value8",
              "code": "code8",
              "amount_1000": 144
            },
            "date_time": {
              "fallback_value": "fallback_value6",
              "day_of_week": 108,
              "year": 76,
              "month": 148,
              "day_of_month": 20,
              "hour": 190,
              "minute": 192,
              "calendar": "calendar8"
            }
          }
        ]
      },
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "text-string",
            "image": {
              "link": "link6"
            },
            "currency": {
              "fallback_value": "fallback_value8",
              "code": "code8",
              "amount_1000": 144
            },
            "date_time": {
              "fallback_value": "fallback_value6",
              "day_of_week": 108,
              "year": 76,
              "month": 148,
              "day_of_month": 20,
              "hour": 190,
              "minute": 192,
              "calendar": "calendar8"
            }
          },
          {
            "type": "currency",
            "currency": {
              "fallback_value": "$100.99",
              "code": "USD",
              "amount_1000": 100990
            },
            "image": {
              "link": "link6"
            },
            "text": "text4",
            "date_time": {
              "fallback_value": "fallback_value6",
              "day_of_week": 108,
              "year": 76,
              "month": 148,
              "day_of_month": 20,
              "hour": 190,
              "minute": 192,
              "calendar": "calendar8"
            }
          },
          {
            "type": "date_time",
            "date_time": {
              "fallback_value": "February 25, 1977",
              "day_of_week": 5,
              "year": 1977,
              "month": 2,
              "day_of_month": 25,
              "hour": 15,
              "minute": 33,
              "calendar": "GREGORIAN"
            },
            "image": {
              "link": "link6"
            },
            "text": "text4",
            "currency": {
              "fallback_value": "fallback_value8",
              "code": "code8",
              "amount_1000": 144
            }
          }
        ]
      }
    ]
  }
}
```

