# Webhook Payload Reference

```java
WebhookPayloadReferenceController webhookPayloadReferenceController = client.getWebhookPayloadReferenceController();
```

## Class Name

`WebhookPayloadReferenceController`

## Methods

* [Received Text Message](../../doc/controllers/webhook-payload-reference.md#received-text-message)
* [Received Text Message With Show Security Notifications](../../doc/controllers/webhook-payload-reference.md#received-text-message-with-show-security-notifications)
* [Received Message With Reaction](../../doc/controllers/webhook-payload-reference.md#received-message-with-reaction)
* [Received Media Message With Image](../../doc/controllers/webhook-payload-reference.md#received-media-message-with-image)
* [Received Media Message With Sticker](../../doc/controllers/webhook-payload-reference.md#received-media-message-with-sticker)
* [Received Contact Messages](../../doc/controllers/webhook-payload-reference.md#received-contact-messages)
* [Received Static Location Messages](../../doc/controllers/webhook-payload-reference.md#received-static-location-messages)
* [Received Message Triggered by Click to Whats App Ads](../../doc/controllers/webhook-payload-reference.md#received-message-triggered-by-click-to-whats-app-ads)
* [Received Unknown Messages](../../doc/controllers/webhook-payload-reference.md#received-unknown-messages)
* [Message Status Update Notifications](../../doc/controllers/webhook-payload-reference.md#message-status-update-notifications)
* [Received Callback From a Quick Reply Button Click](../../doc/controllers/webhook-payload-reference.md#received-callback-from-a-quick-reply-button-click)
* [Status Message Sent - User Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-sent---user-initiated)
* [Status Message Sent - Business-Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-sent---business-initiated)
* [Status Message Sent - Business Reply to User](../../doc/controllers/webhook-payload-reference.md#status-message-sent---business-reply-to-user)
* [Status Message Delivered - User Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---user-initiated)
* [Status Message Delivered - Business From User-Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---business-from-user-initiated)
* [Status Message Delivered - Business Delivered From User](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---business-delivered-from-user)
* [Status Message Deleted](../../doc/controllers/webhook-payload-reference.md#status-message-deleted)
* [Status Message Failed](../../doc/controllers/webhook-payload-reference.md#status-message-failed)
* [Received Product Enquiry Message](../../doc/controllers/webhook-payload-reference.md#received-product-enquiry-message)
* [Received Order Messages](../../doc/controllers/webhook-payload-reference.md#received-order-messages)
* [Status Transaction Status - Order Details Message](../../doc/controllers/webhook-payload-reference.md#status-transaction-status---order-details-message)


# Received Text Message

The following is an example of a text message you received from a customer:

```java
CompletableFuture<Void> receivedTextMessageAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedTextMessageAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Text Message With Show Security Notifications

The following is an example of a text message you receive from a customer, when you have the **`show_security_notifications`** parameter set to **`true`** in the **application settings**.

```java
CompletableFuture<Void> receivedTextMessageWithShowSecurityNotificationsAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedTextMessageWithShowSecurityNotificationsAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Message With Reaction

If the message being reacted to is more than 30 days old the reaction message webhook will not be delivered. Note that for reactions, the **`timestamp`** value indicates when the customer sent the reaction, not when the Webhook was generated.

```java
CompletableFuture<Void> receivedMessageWithReactionAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedMessageWithReactionAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Media Message With Image

When a message with media is received, the WhatsApp Business API downloads the media. A notification is sent to your Webhook once the media is downloaded.

The Webhook notification contains information that identifies the media object and enables you to find and retrieve the object. [Use the media endpoints to retrieve the media](#39a02bc0-ede1-4848-b24e-4ac3d501aaea).

```java
CompletableFuture<Void> receivedMediaMessageWithImageAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedMediaMessageWithImageAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Media Message With Sticker

When you receive a media message containing a sticker, WhatsApp Business API downloads the sticker and a notification is sent to your Webhook once the sticker is downloaded.

The Webhook notification contains information that identifies the media object and allows you to find and retrieve the object. [Use the media endpoints to retrieve the media](https://desktop.postman.com/?desktopVersion=9.16.0&userId=14291747&teamId=1367031).

```java
CompletableFuture<Void> receivedMediaMessageWithStickerAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedMediaMessageWithStickerAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Contact Messages

The following is an example of a contact message you received from a customer:

```java
CompletableFuture<Void> receivedContactMessagesAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedContactMessagesAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Static Location Messages

The following is an example of a static location message you received from a customer.

```java
CompletableFuture<Void> receivedStaticLocationMessagesAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedStaticLocationMessagesAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Message Triggered by Click to Whats App Ads

```java
CompletableFuture<Void> receivedMessageTriggeredByClickToWhatsAppAdsAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedMessageTriggeredByClickToWhatsAppAdsAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Unknown Messages

It’s possible to receive an unknown message callback notification. The following is an example of a message you received from a customer that is not supported.

```java
CompletableFuture<Void> receivedUnknownMessagesAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedUnknownMessagesAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Message Status Update Notifications

The WhatsApp Business API sends notifications to inform you of the status of the messages between you and users. When a message is sent successfully, you receive a notification when the message is sent, delivered, and read. The order of these notifications in your app may not reflect the actual timing of the message status. You can view the timestamp to determine the timing.

The following is an example of successful message status update Webhooks:

```java
CompletableFuture<Void> messageStatusUpdateNotificationsAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.messageStatusUpdateNotificationsAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Callback From a Quick Reply Button Click

When your customer clicks on a quick reply button in an [interactive message template](#eed16be1-5e49-4a48-8710-398820b4b5dd), a response is sent. Below is an example of the callback format.

```java
CompletableFuture<Void> receivedCallbackFromAQuickReplyButtonClickAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedCallbackFromAQuickReplyButtonClickAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Sent - User Initiated

The following notification is received when a business sends a message as part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a free entry point):

```java
CompletableFuture<Void> statusMessageSentUserInitiatedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageSentUserInitiatedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Sent - Business-Initiated

The following notification is received when a business sends a message as part of a [business-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works):

```java
CompletableFuture<Void> statusMessageSentBusinessInitiatedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageSentBusinessInitiatedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Sent - Business Reply to User

```java
CompletableFuture<Void> statusMessageSentBusinessReplyToUserAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageSentBusinessReplyToUserAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Delivered - User Initiated

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points)):

```java
CompletableFuture<Void> statusMessageDeliveredUserInitiatedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageDeliveredUserInitiatedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Delivered - Business From User-Initiated

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points)):

```java
CompletableFuture<Void> statusMessageDeliveredBusinessFromUserInitiatedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageDeliveredBusinessFromUserInitiatedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Delivered - Business Delivered From User

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) originating from a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points):

```java
CompletableFuture<Void> statusMessageDeliveredBusinessDeliveredFromUserAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageDeliveredBusinessDeliveredFromUserAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Deleted

Currently, the Cloud API does not support webhook status updates for deleted messages. If a user deletes a message, you will receive a webhook with an error code for an unsupported message type:

```java
CompletableFuture<Void> statusMessageDeletedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageDeletedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Message Failed

The following notification shows a Webhook with failed status:

```java
CompletableFuture<Void> statusMessageFailedAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusMessageFailedAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Product Enquiry Message

A Product Enquiry Message is received when a user is asking for more information about a specific product. These can be received as in two scenarios:<ol><li>When a customer replies to Single or Multi-Product Messages</li><li>When a customer accesses a business’ catalog through another entry point, navigates to a **Product Details Page**, and clicks **Message Business about this Product**.</li></ol>

```java
CompletableFuture<Void> receivedProductEnquiryMessageAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedProductEnquiryMessageAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Received Order Messages

```java
CompletableFuture<Void> receivedOrderMessagesAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.receivedOrderMessagesAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Status Transaction Status - Order Details Message

The following notification is received when a business sends a message which opens a service [conversation](https://developers.facebook.com/docs/whatsapp/pricing#conversations):

```java
CompletableFuture<Void> statusTransactionStatusOrderDetailsMessageAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookPayloadReferenceController.statusTransactionStatusOrderDetailsMessageAsync().thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

