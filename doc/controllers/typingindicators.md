# Typingindicators

```java
TypingindicatorsController typingindicatorsController = client.getTypingindicatorsController();
```

## Class Name

`TypingindicatorsController`


# Send Typing Indicator and Read Receipt

- Guide: [Typing indicators](https://developers.facebook.com/docs/whatsapp/cloud-api/typing-indicators)

- Endpoint reference: [WhatsApp Business Phone Number &gt; Messages](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/messages/#Creating)

```java
CompletableFuture<SendTypingIndicatorAndReadReceipt> sendTypingIndicatorAndReadReceiptAsync(
    final SendTypingIndicatorAndReadReceiptRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTypingIndicatorAndReadReceiptRequest`](../../doc/models/send-typing-indicator-and-read-receipt-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendTypingIndicatorAndReadReceipt`](../../doc/models/send-typing-indicator-and-read-receipt.md)

## Example Usage

```java
SendTypingIndicatorAndReadReceiptRequest body = new SendTypingIndicatorAndReadReceiptRequest.Builder(
    "whatsapp",
    "read",
    "<WHATSAPP_MESSAGE_ID>",
    new TypingIndicator.Builder(
        "text"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

typingindicatorsController.sendTypingIndicatorAndReadReceiptAsync(body, phoneNumberID).thenAccept(result -> {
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
  "success": true
}
```

