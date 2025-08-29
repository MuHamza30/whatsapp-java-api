
# Metric

## Structure

`Metric`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Granularity` | `String` | Required | - | String getGranularity() | setGranularity(String granularity) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `DataPoints` | [`List<DataPoint>`](../../doc/models/data-point.md) | Required | - | List<DataPoint> getDataPoints() | setDataPoints(List<DataPoint> dataPoints) |

## Example (as JSON)

```json
{
  "granularity": "DAY",
  "name": "ENDPOINT_REQUEST_COUNT",
  "data_points": [
    {
      "timestamp": "2024-01-28T08:00:00+0000",
      "data": [
        {
          "key": "value",
          "value": 138
        }
      ]
    },
    {
      "timestamp": "2024-01-29T08:00:00+0000",
      "data": [
        {
          "key": "value",
          "value": 361
        }
      ]
    }
  ]
}
```

