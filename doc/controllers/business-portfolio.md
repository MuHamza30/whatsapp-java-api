# Business Portfolio

```java
BusinessPortfolioController businessPortfolioController = client.getBusinessPortfolioController();
```

## Class Name

`BusinessPortfolioController`


# Get Business Portfolio Specific Fields

Endpoint reference: [Business](https://developers.facebook.com/docs/marketing-api/reference/business/)

```java
CompletableFuture<ExampleResponse29> getBusinessPortfolioSpecificFieldsAsync(
    final String fields,
    final String businessID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `String` | Query, Required | - |
| `businessID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse29`](../../doc/models/example-response-29.md)

## Example Usage

```java
String fields = "id,name,timezone_id";
String businessID = "Business-ID4";

businessPortfolioController.getBusinessPortfolioSpecificFieldsAsync(fields, businessID).thenAccept(result -> {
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
  "id": "506914307656634",
  "name": "Lucky Shrub",
  "timezone_id": 0
}
```

