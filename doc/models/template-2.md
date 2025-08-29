
# Template 2

## Structure

`Template2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `Components` | [`List<Component1>`](../../doc/models/component-1.md) | Required | - | List<Component1> getComponents() | setComponents(List<Component1> components) |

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
```

