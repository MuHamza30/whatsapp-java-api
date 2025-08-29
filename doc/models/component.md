
# Component

## Structure

`Component`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Parameters` | [`List<Parameter>`](../../doc/models/parameter.md) | Required | - | List<Parameter> getParameters() | setParameters(List<Parameter> parameters) |

## Example (as JSON)

```json
{
  "type": "body",
  "parameters": [
    {
      "type": "text",
      "text": "text-string",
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
      "text": "text4",
      "currency": {
        "fallback_value": "fallback_value8",
        "code": "code8",
        "amount_1000": 144
      }
    }
  ]
}
```

