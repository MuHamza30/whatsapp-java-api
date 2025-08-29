
# Component 2

## Structure

`Component2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Parameters` | [`List<Parameter2>`](../../doc/models/parameter-2.md) | Required | - | List<Parameter2> getParameters() | setParameters(List<Parameter2> parameters) |
| `SubType` | `String` | Optional | - | String getSubType() | setSubType(String subType) |
| `Index` | `String` | Optional | - | String getIndex() | setIndex(String index) |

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
      },
      "payload": "payload0"
    }
  ],
  "sub_type": "sub_type2",
  "index": "index4"
}
```

