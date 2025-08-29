# Payments API-IN

```java
PaymentsAPIINController paymentsAPIINController = client.getPaymentsAPIINController();
```

## Class Name

`PaymentsAPIINController`

## Methods

* [Send Order Details Message](../../doc/controllers/payments-api-in.md#send-order-details-message)
* [Send Order Status Message](../../doc/controllers/payments-api-in.md#send-order-status-message)


# Send Order Details Message

**These APIs are in beta. Please reach out to Meta Business Engineering teams with your WABA ID to gain access.**

Guide: [Payments API - IN](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-in)

```java
CompletableFuture<SendOrderDetailsMessage> sendOrderDetailsMessageAsync(
    final SendOrderDetailsMessageRequest1 body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderDetailsMessageRequest1`](../../doc/models/send-order-details-message-request-1.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendOrderDetailsMessage`](../../doc/models/send-order-details-message.md)

## Example Usage

```java
SendOrderDetailsMessageRequest1 body = new SendOrderDetailsMessageRequest1.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-WA-Phone-Number}}",
    "interactive",
    new Interactive12.Builder(
        "order_details",
        new Header8.Builder(
            "image",
            new Image2.Builder(
                "https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Home_made_sour_dough_bread.jpg/640px-Home_made_sour_dough_bread.jpg"
            )
            .build()
        )
        .build(),
        new Body.Builder(
            "your-text-body-content"
        )
        .build(),
        new Footer.Builder(
            "your-text-footer-content"
        )
        .build(),
        new Action14.Builder(
            "review_and_pay",
            new Parameters8.Builder(
                "unique-reference-id",
                "digital-goods",
                "upi",
                "my-payment-config-name",
                "INR",
                new TotalAmount.Builder(
                    1100,
                    100
                )
                .build(),
                new Order2.Builder(
                    "pending",
                    Arrays.asList(
                        new Item.Builder(
                            "1234567",
                            "bread",
                            new Amount.Builder(
                                1500,
                                100
                            )
                            .build(),
                            new SaleAmount.Builder(
                                1000,
                                100
                            )
                            .build(),
                            1
                        )
                        .build()
                    ),
                    new Subtotal.Builder(
                        1000,
                        100
                    )
                    .build(),
                    new Tax.Builder(
                        100,
                        100,
                        "optional_text"
                    )
                    .build(),
                    new Shipping.Builder(
                        100,
                        100,
                        "optional_text"
                    )
                    .build(),
                    new Discount.Builder(
                        100,
                        100,
                        "optional_text",
                        "optional_text"
                    )
                    .build()
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

paymentsAPIINController.sendOrderDetailsMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "input": "+1-631-555-5555",
      "wa_id": "16315555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGFlaCGg0xcvAdgmZ9plHrf2Mh-o"
    }
  ]
}
```


# Send Order Status Message

**These APIs are in beta. Please reach out to Meta Business Engineering teams with your WABA ID to gain access.**

Guide: [Payments API - IN](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-in)

```java
CompletableFuture<SendOrderStatusMessage> sendOrderStatusMessageAsync(
    final SendOrderStatusMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderStatusMessageRequest`](../../doc/models/send-order-status-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendOrderStatusMessage`](../../doc/models/send-order-status-message.md)

## Example Usage

```java
SendOrderStatusMessageRequest body = new SendOrderStatusMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-WA-Phone-Number}}",
    "interactive",
    new Interactive11.Builder(
        "order_status",
        new Body.Builder(
            "your-text-body-content"
        )
        .build(),
        new Action13.Builder(
            "review_order",
            new Parameters7.Builder(
                "unique-reference-id",
                new Order1.Builder(
                    "processing",
                    "optional-text"
                )
                .build()
            )
            .build()
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

paymentsAPIINController.sendOrderStatusMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "input": "+1-631-555-5555",
      "wa_id": "16315555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGFlaCGg0xcvAdgmZ9plHrf2Mh-o"
    }
  ]
}
```

