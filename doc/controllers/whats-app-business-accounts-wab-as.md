# Whats App Business Accounts WAB As

```java
WhatsAppBusinessAccountsWABAsController whatsAppBusinessAccountsWABAsController = client.getWhatsAppBusinessAccountsWABAsController();
```

## Class Name

`WhatsAppBusinessAccountsWABAsController`

## Methods

* [Get WABA](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-waba)
* [Get Owned WAB As](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-owned-wab-as)
* [Get Shared WAB As](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-shared-wab-as)


# Get WABA

- Endpoint reference: [WhatsApp Business Account](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account)

```java
CompletableFuture<ExampleResponse> getWABAAsync(
    final String wABAID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse`](../../doc/models/example-response.md)

## Example Usage

```java
String wABAID = "WABA-ID2";

whatsAppBusinessAccountsWABAsController.getWABAAsync(wABAID).thenAccept(result -> {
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
  "id": "104996122399160",
  "name": "Lucky Shrub",
  "timezone_id": "1",
  "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea"
}
```


# Get Owned WAB As

Endpoint reference: [Business > Extended Credits](https://developers.facebook.com/docs/marketing-api/reference/business/extendedcredits/)

```java
CompletableFuture<ExampleResponse1> getOwnedWABAsAsync(
    final String businessID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse1`](../../doc/models/example-response-1.md)

## Example Usage

```java
String businessID = "Business-ID4";

whatsAppBusinessAccountsWABAsController.getOwnedWABAsAsync(businessID).thenAccept(result -> {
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
      "id": "104996122399160",
      "name": "Lucky Shrub",
      "timezone_id": "1",
      "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea"
    },
    {
      "id": "102290129340398",
      "name": "Test WhatsApp Business Account",
      "timezone_id": "1",
      "message_template_namespace": "ba30dd89_2ebd_41e4_b805_f2c05ae04cc9"
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIUnpPVXRnY3BPN19rTVItOG51T291YURjV3BaeXRXU29adDVreS04ekhSNl9YWTlfdmN3SHlyTEk1a2FRdnlWanBqM1FuQm1uZAHhfYl9UMTNCYjM3MWV3",
      "after": "QVFIUjBrRUs5QVJuUDhDSmZARMlc2dXRYNXBmMjMtRUt3SmFlbk9PRk43azdiN1VQaW1HcnRkejFzZATNoNDdTdGVWMDhjamVvY25HWnI4WjIzX0hYSk40NHhB"
    }
  }
}
```


# Get Shared WAB As

```java
CompletableFuture<GetListOfSharedWABAs> getSharedWABAsAsync(
    final String businessID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `String` | Template, Required | - |

## Response Type

[`GetListOfSharedWABAs`](../../doc/models/get-list-of-shared-wab-as.md)

## Example Usage

```java
String businessID = "Business-ID4";

whatsAppBusinessAccountsWABAsController.getSharedWABAsAsync(businessID).thenAccept(result -> {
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
      "id": 1906385232743451,
      "name": "My WhatsApp Business Account",
      "currency": "USD",
      "timezone_id": "1",
      "message_template_namespace": "abcdefghijk_12lmnop"
    },
    {
      "id": 1972385232742141,
      "name": "My Regional Account",
      "currency": "INR",
      "timezone_id": "5",
      "message_template_namespace": "12abcdefghijk_34lmnop"
    }
  ],
  "paging": {
    "cursors": {
      "before": "abcdefghij",
      "after": "klmnopqr"
    }
  }
}
```

