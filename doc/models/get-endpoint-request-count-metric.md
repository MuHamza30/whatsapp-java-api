
# Get Endpoint Request Count Metric

## Structure

`GetEndpointRequestCountMetric`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Metric` | [`Metric`](../../doc/models/metric.md) | Required | - | Metric getMetric() | setMetric(Metric metric) |

## Example (as JSON)

```json
{
  "id": "flow-1",
  "metric": {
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
}
```

