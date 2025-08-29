# Billing

- Help Center Article: [About billing for your WhatsApp Business Account](https://www.facebook.com/business/help/2225184664363779)

```java
BillingController billingController = client.getBillingController();
```

## Class Name

`BillingController`


# Get Credit Lines

- Endpoint reference: [Business > Extendedcredits](https://developers.facebook.com/docs/marketing-api/reference/extended-credit/)

```java
CompletableFuture<ExampleResponse31> getCreditLinesAsync(
    final String businessID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse31`](../../doc/models/example-response-31.md)

## Example Usage

```java
String businessID = "Business-ID4";

billingController.getCreditLinesAsync(businessID).thenAccept(result -> {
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
  "data": [
    {
      "id": "1972385232742146",
      "legal_entity_name": "Lucky Shrub"
    }
  ]
}
```

