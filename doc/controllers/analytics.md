# Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)

```java
AnalyticsController analyticsController = client.getAnalyticsController();
```

## Class Name

`AnalyticsController`

## Methods

* [Get Analytics](../../doc/controllers/analytics.md#get-analytics)
* [Get Conversation Analytics](../../doc/controllers/analytics.md#get-conversation-analytics)


# Get Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)
- Endpoint reference: [WhatsApp Business Account > Analytics](https://developers.facebook.com/docs/graph-api/reference/waba-analytics/)

```java
CompletableFuture<ExampleReponse> getAnalyticsAsync(
    final String fields,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleReponse`](../../doc/models/example-reponse.md)

## Example Usage

```java
String fields = "analytics.start(1680503760).end(1680564980).granularity(DAY).phone_numbers([]).country_codes([\"US\", \"BR\"])";
String wABAID = "WABA-ID2";

analyticsController.getAnalyticsAsync(fields, wABAID).thenAccept(result -> {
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
  "analytics": {
    "phone_numbers": [
      "16505550111",
      "16505550112",
      "16505550113"
    ],
    "country_codes": [
      "US",
      "BR"
    ],
    "granularity": "DAY",
    "data_points": [
      {
        "start": 1543543200,
        "end": 1543629600,
        "sent": 196093,
        "delivered": 179715
      },
      {
        "start": 1543629600,
        "end": 1543716000,
        "sent": 147649,
        "delivered": 139032
      },
      {
        "start": 1543716000,
        "end": 1543802400,
        "sent": 61988,
        "delivered": 58830
      },
      {
        "start": 1543802400,
        "end": 1543888800,
        "sent": 132465,
        "delivered": 124392
      },
      {
        "start": 1543888800,
        "end": 1543975200,
        "sent": 181002,
        "delivered": 167335
      },
      {
        "start": 1543975200,
        "end": 1544061600,
        "sent": 168687,
        "delivered": 157838
      },
      {
        "start": 1544061600,
        "end": 1544148000,
        "sent": 161832,
        "delivered": 152383
      }
    ]
  },
  "id": "952305634918047"
}
```


# Get Conversation Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)
- Endpoint reference: [WhatsApp Business Account > Analytics](https://developers.facebook.com/docs/graph-api/reference/waba-analytics/)

```java
CompletableFuture<ExampleResponse30> getConversationAnalyticsAsync(
    final String fields,
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse30`](../../doc/models/example-response-30.md)

## Example Usage

```java
String fields = "conversation_analytics.start(1656661480).end(1674859480).granularity(MONTHLY).conversation_directions([\"business_initiated\"]).dimensions([\"conversation_type\", \"conversation_direction\"])";
String wABAID = "WABA-ID2";

analyticsController.getConversationAnalyticsAsync(fields, wABAID).thenAccept(result -> {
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
  "analytics": {
    "phone_numbers": [
      "16505550111",
      "16505550112",
      "16505550113"
    ],
    "country_codes": [
      "US",
      "BR"
    ],
    "granularity": "DAY",
    "data_points": [
      {
        "start": 1543543200,
        "end": 1543629600,
        "sent": 196093,
        "delivered": 179715
      },
      {
        "start": 1543629600,
        "end": 1543716000,
        "sent": 147649,
        "delivered": 139032
      },
      {
        "start": 1543716000,
        "end": 1543802400,
        "sent": 61988,
        "delivered": 58830
      },
      {
        "start": 1543802400,
        "end": 1543888800,
        "sent": 132465,
        "delivered": 124392
      },
      {
        "start": 1543888800,
        "end": 1543975200,
        "sent": 181002,
        "delivered": 167335
      },
      {
        "start": 1543975200,
        "end": 1544061600,
        "sent": 168687,
        "delivered": 157838
      },
      {
        "start": 1544061600,
        "end": 1544148000,
        "sent": 161832,
        "delivered": 152383
      }
    ]
  },
  "id": "952305634918047"
}
```

