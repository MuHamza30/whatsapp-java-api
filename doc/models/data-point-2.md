
# Data Point 2

## Structure

`DataPoint2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Timestamp` | `String` | Required | - | String getTimestamp() | setTimestamp(String timestamp) |
| `Data` | [`List<Data6>`](../../doc/models/data-6.md) | Required | - | List<Data6> getData() | setData(List<Data6> data) |

## Example (as JSON)

```json
{
  "timestamp": "2024-01-28T08:00:00+0000",
  "data": [
    {
      "key": "value",
      "value": 0.12625250501002
    }
  ]
}
```

