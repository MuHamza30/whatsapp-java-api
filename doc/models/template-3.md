
# Template 3

## Structure

`Template3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `Components` | [`List<Component2>`](../../doc/models/component-2.md) | Required | - | List<Component2> getComponents() | setComponents(List<Component2> components) |

## Example (as JSON)

```json
{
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
```

