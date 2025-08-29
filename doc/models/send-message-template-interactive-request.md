
# Send Message Template Interactive Request

## Structure

`SendMessageTemplateInteractiveRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Template` | [`Template3`](../../doc/models/template-3.md) | Required | - | Template3 getTemplate() | setTemplate(Template3 template) |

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
            },
            "payload": "payload0"
          }
        ],
        "sub_type": "sub_type8",
        "index": "index8"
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
            },
            "payload": "payload0"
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
            },
            "payload": "payload0"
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
            },
            "payload": "payload0"
          }
        ],
        "sub_type": "sub_type8",
        "index": "index8"
      },
      {
        "type": "button",
        "sub_type": "quick_reply",
        "index": "0",
        "parameters": [
          {
            "type": "payload",
            "payload": "aGlzIHRoaXMgaXMgY29v",
            "image": {
              "link": "link6"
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
        "type": "button",
        "sub_type": "quick_reply",
        "index": "1",
        "parameters": [
          {
            "type": "payload",
            "payload": "9rwnB8RbYmPF5t2Mn09x4h",
            "image": {
              "link": "link6"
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
      }
    ]
  }
}
```

