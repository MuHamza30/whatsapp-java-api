
# Parameter 2

## Structure

`Parameter2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Image` | [`Image2`](../../doc/models/image-2.md) | Optional | - | Image2 getImage() | setImage(Image2 image) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Currency` | [`Currency`](../../doc/models/currency.md) | Optional | - | Currency getCurrency() | setCurrency(Currency currency) |
| `DateTime` | [`DateTime`](../../doc/models/date-time.md) | Optional | - | DateTime getDateTime() | setDateTime(DateTime dateTime) |
| `Payload` | `String` | Optional | - | String getPayload() | setPayload(String payload) |

## Example (as JSON)

```json
{
  "type": "image",
  "image": {
    "link": "http(s)://the-image-url"
  },
  "text": "text8",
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
  "payload": "payload4"
}
```

