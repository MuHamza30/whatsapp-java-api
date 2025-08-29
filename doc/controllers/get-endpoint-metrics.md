# Get Endpoint Metrics

```java
GetEndpointMetricsController getEndpointMetricsController = client.getGetEndpointMetricsController();
```

## Class Name

`GetEndpointMetricsController`

## Methods

* [Get Endpoint Request Count Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-count-metric)
* [Get Endpoint Request Error Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-error-metric)
* [Get Endpoint Request Error Rate Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-error-rate-metric)
* [Get Endpoint Request Latencies Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-latencies-metric)
* [Get Endpoint Availability Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-availability-metric)


# Get Endpoint Request Count Metric

Can request specific fields by enabling the \`fields\` query param

```java
CompletableFuture<GetEndpointRequestCountMetric> getEndpointRequestCountMetricAsync(
    final String fields,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`GetEndpointRequestCountMetric`](../../doc/models/get-endpoint-request-count-metric.md)

## Example Usage

```java
String fields = "metric.name(ENDPOINT_REQUEST_COUNT).granularity(DAY).since(2024-01-28).until(2024-01-30)";
String flowID = "Flow-ID4";

getEndpointMetricsController.getEndpointRequestCountMetricAsync(fields, flowID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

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


# Get Endpoint Request Error Metric

Can request specific fields by enabling the \`fields\` query param

```java
CompletableFuture<GetEndpointRequestErrorMetric> getEndpointRequestErrorMetricAsync(
    final String fields,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`GetEndpointRequestErrorMetric`](../../doc/models/get-endpoint-request-error-metric.md)

## Example Usage

```java
String fields = "metric.name(ENDPOINT_REQUEST_ERROR).granularity(DAY).since(2024-01-28).until(2024-01-30)";
String flowID = "Flow-ID4";

getEndpointMetricsController.getEndpointRequestErrorMetricAsync(fields, flowID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_REQUEST_ERROR",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "timeout_error",
            "value": 25
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "timeout_error",
            "value": 64
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Request Error Rate Metric

Can request specific fields by enabling the \`fields\` query param

```java
CompletableFuture<GetEndpointRequestErrorRateMetric> getEndpointRequestErrorRateMetricAsync(
    final String fields,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`GetEndpointRequestErrorRateMetric`](../../doc/models/get-endpoint-request-error-rate-metric.md)

## Example Usage

```java
String fields = "metric.name(ENDPOINT_REQUEST_ERROR_RATE).granularity(LIFETIME).since(2024-01-28).until(2024-01-30)";
String flowID = "Flow-ID4";

getEndpointMetricsController.getEndpointRequestErrorRateMetricAsync(fields, flowID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "LIFETIME",
    "name": "ENDPOINT_REQUEST_ERROR_RATE",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "value",
            "value": 0.12625250501002
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Request Latencies Metric

Can request specific fields by enabling the \`fields\` query param

```java
CompletableFuture<GetEndpointRequestLatenciesMetric> getEndpointRequestLatenciesMetricAsync(
    final String fields,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`GetEndpointRequestLatenciesMetric`](../../doc/models/get-endpoint-request-latencies-metric.md)

## Example Usage

```java
String fields = "metric.name(ENDPOINT_REQUEST_LATENCY_SECONDS_CEIL).granularity(DAY).since(2024-01-28).until(2024-01-30)";
String flowID = "Flow-ID4";

getEndpointMetricsController.getEndpointRequestLatenciesMetricAsync(fields, flowID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_REQUEST_LATENCY_SECONDS_CEIL",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "1",
            "value": 106
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "1",
            "value": 328
          },
          {
            "key": "2",
            "value": 2
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Availability Metric

Can request specific fields by enabling the \`fields\` query param

```java
CompletableFuture<GetEndpointAvailabilityMetric> getEndpointAvailabilityMetricAsync(
    final String fields,
    final String flowID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `flowID` | `String` | Template, Required | - |

## Response Type

[`GetEndpointAvailabilityMetric`](../../doc/models/get-endpoint-availability-metric.md)

## Example Usage

```java
String fields = "metric.name(ENDPOINT_AVAILABILITY).granularity(DAY).since(2024-01-28).until(2024-01-30)";
String flowID = "Flow-ID4";

getEndpointMetricsController.getEndpointAvailabilityMetricAsync(fields, flowID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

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

