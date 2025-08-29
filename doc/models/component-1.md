
# Component 1

## Structure

`Component1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Parameters` | [`List<Parameter1>`](../../doc/models/parameter-1.md) | Required | - | List<Parameter1> getParameters() | setParameters(List<Parameter1> parameters) |

## Example (as JSON)

```json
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
}
```

