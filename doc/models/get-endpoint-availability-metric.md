
# Get Endpoint Availability Metric

## Structure

`GetEndpointAvailabilityMetric`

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
    "name": "ENDPOINT_AVAILABILITY",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "succeeded",
            "value": 713
          },
          {
            "key": "failed",
            "value": 335
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "succeeded",
            "value": 623
          },
          {
            "key": "failed",
            "value": 2
          }
        ]
      }
    ]
  }
}
```

