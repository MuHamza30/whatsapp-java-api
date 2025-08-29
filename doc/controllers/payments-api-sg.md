# Payments API-SG

```java
PaymentsAPISGController paymentsAPISGController = client.getPaymentsAPISGController();
```

## Class Name

`PaymentsAPISGController`

## Methods

* [Send Order Details Message](../../doc/controllers/payments-api-sg.md#send-order-details-message)
* [Send Order Status Message](../../doc/controllers/payments-api-sg.md#send-order-status-message)


# Send Order Details Message

Guide: [Payments API - SG](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-sg)

```java
CompletableFuture<SendOrderDetailsMessage> sendOrderDetailsMessageAsync(
    final SendOrderDetailsMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderDetailsMessageRequest`](../../doc/models/send-order-details-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendOrderDetailsMessage`](../../doc/models/send-order-details-message.md)

## Example Usage

```java
SendOrderDetailsMessageRequest body = new SendOrderDetailsMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-WA-ID}}",
    "interactive",
    new Interactive10.Builder(
        "order_details",
        new OrderDetails.Builder(
            new Header7.Builder(
                "image",
                new Image6.Builder(
                    "http(s)://the-url",
                    new Provider.Builder(
                        "provider-name"
                    )
                    .build()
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
            new Action12.Builder(
                "unique-reference-id",
                "digital-goods",
                "p2m-lite:stripe",
                "my-payment-config-name",
                "SGD",
                new TotalAmount.Builder(
                    1000,
                    100
                )
                .build(),
                new Order.Builder(
                    "pending",
                    Arrays.asList(
                        new Item.Builder(
                            "1234567",
                            "bread",
                            new Amount.Builder(
                                10000,
                                100
                            )
                            .build(),
                            new SaleAmount.Builder(
                                100,
                                100
                            )
                            .build(),
                            1
                        )
                        .build()
                    ),
                    new Subtotal.Builder(
                        20000,
                        100
                    )
                    .build(),
                    new Tax.Builder(
                        1000,
                        100,
                        "optional_text"
                    )
                    .build(),
                    new Shipping.Builder(
                        1000,
                        100,
                        "optional_text"
                    )
                    .build(),
                    new Discount.Builder(
                        1000,
                        100,
                        "optional_text",
                        "optional_text"
                    )
                    .build(),
                    "optional-catalog_id",
                    new Expiration.Builder(
                        "utc_timestamp_in_seconds",
                        "cancellation-explanation"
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

paymentsAPISGController.sendOrderDetailsMessageAsync(body, phoneNumberID).thenAccept(result -> {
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

Guide: [Payments API - SG](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-sg)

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
    "{{Recipient-WA-ID}}",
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
                "unique-reference-id-from-order-details-msg",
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

paymentsAPISGController.sendOrderStatusMessageAsync(body, phoneNumberID).thenAccept(result -> {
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

