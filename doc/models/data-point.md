
# Data Point

## Structure

`DataPoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Timestamp` | `String` | Required | - | String getTimestamp() | setTimestamp(String timestamp) |
| `Data` | [`List<Data4>`](../../doc/models/data-4.md) | Required | - | List<Data4> getData() | setData(List<Data4> data) |

## Example (as JSON)

```json
{
  "timestamp": "2024-01-28T08:00:00+0000",
  "data": [
    {
      "key": "value",
      "value": 138
    }
  ]
}
```

