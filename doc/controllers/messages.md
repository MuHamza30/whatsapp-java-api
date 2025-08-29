# Messages

<!-- 
You can use this API to send text messages, media, and message templates to your customers. To send a message, create a **Message** object. Each message is identified by a unique ID. You can also mark an incoming message as read through the `/messages` endpoint. You can track message status with Webhooks by ID. 
-->
Use the **`/{{Phone-Number-ID}}/messages`** endpoint to send text messages, media (audio, documents, images, and video), and message templates to your customers. For more information relating to the messages you can send, see [Messages](#1f4f7644-cc97-40b5-b8e4-c19da268fff1).

Messages are identified by a unique ID. You can track message status in the Webhooks through its ID. You could also mark an incoming message as read through the **`/{{Phone-Number-ID}}/messages`** endpoint.

## Prerequisites

* [User Access Token](https://developers.facebook.com/docs/facebook-login/access-tokens#usertokens) with **`whatsapp_business_messaging`** permission
* `phone-number-id` for your registered WhatsApp account. See [Get Phone Number](#c72d9c17-554d-4ae1-8f9e-b28a94010b28).

```java
MessagesController messagesController = client.getMessagesController();
```

## Class Name

`MessagesController`

## Methods

* [Send Text Message](../../doc/controllers/messages.md#send-text-message)
* [Send Reply to Text Message](../../doc/controllers/messages.md#send-reply-to-text-message)
* [Send Text Message With Preview URL](../../doc/controllers/messages.md#send-text-message-with-preview-url)
* [Send Reply With Reaction Message](../../doc/controllers/messages.md#send-reply-with-reaction-message)
* [Send Image Message by ID](../../doc/controllers/messages.md#send-image-message-by-id)
* [Send Reply to Image Message by ID](../../doc/controllers/messages.md#send-reply-to-image-message-by-id)
* [Send Image Message by URL](../../doc/controllers/messages.md#send-image-message-by-url)
* [Send Reply to Image Message by URL](../../doc/controllers/messages.md#send-reply-to-image-message-by-url)
* [Send Audio Message by ID](../../doc/controllers/messages.md#send-audio-message-by-id)
* [Send Reply to Audio Message by ID](../../doc/controllers/messages.md#send-reply-to-audio-message-by-id)
* [Send Audio Message by URL](../../doc/controllers/messages.md#send-audio-message-by-url)
* [Send Reply to Audio Message by URL](../../doc/controllers/messages.md#send-reply-to-audio-message-by-url)
* [Send Document Message by ID](../../doc/controllers/messages.md#send-document-message-by-id)
* [Send Reply to Document Message by ID](../../doc/controllers/messages.md#send-reply-to-document-message-by-id)
* [Send Document Message by URL](../../doc/controllers/messages.md#send-document-message-by-url)
* [Send Reply to Document Message by URL](../../doc/controllers/messages.md#send-reply-to-document-message-by-url)
* [Send Sticker Message by ID](../../doc/controllers/messages.md#send-sticker-message-by-id)
* [Send Reply to Sticker Message by ID](../../doc/controllers/messages.md#send-reply-to-sticker-message-by-id)
* [Send Sticker Message by URL](../../doc/controllers/messages.md#send-sticker-message-by-url)
* [Send Reply to Sticker Message by URL](../../doc/controllers/messages.md#send-reply-to-sticker-message-by-url)
* [Send Video Message by ID](../../doc/controllers/messages.md#send-video-message-by-id)
* [Send Reply to Video Message by ID](../../doc/controllers/messages.md#send-reply-to-video-message-by-id)
* [Send Video Message by URL](../../doc/controllers/messages.md#send-video-message-by-url)
* [Send Reply to Video Message by URL](../../doc/controllers/messages.md#send-reply-to-video-message-by-url)
* [Send Contact Message](../../doc/controllers/messages.md#send-contact-message)
* [Send Reply to Contact Message](../../doc/controllers/messages.md#send-reply-to-contact-message)
* [Send Location Message](../../doc/controllers/messages.md#send-location-message)
* [Send Reply to Location Message](../../doc/controllers/messages.md#send-reply-to-location-message)
* [Send Message Template Text](../../doc/controllers/messages.md#send-message-template-text)
* [Send Message Template Media](../../doc/controllers/messages.md#send-message-template-media)
* [Send Message Template Interactive](../../doc/controllers/messages.md#send-message-template-interactive)
* [Send List Message](../../doc/controllers/messages.md#send-list-message)
* [Send Reply to List Message](../../doc/controllers/messages.md#send-reply-to-list-message)
* [Send Reply Button](../../doc/controllers/messages.md#send-reply-button)
* [Mark Message as Read](../../doc/controllers/messages.md#mark-message-as-read)
* [Send Single Product Message](../../doc/controllers/messages.md#send-single-product-message)
* [Send Multi-Product Message](../../doc/controllers/messages.md#send-multi-product-message)
* [Send Catalog Message](../../doc/controllers/messages.md#send-catalog-message)
* [Send Catalog Template Message](../../doc/controllers/messages.md#send-catalog-template-message)


# Send Text Message

To send a text message, make a **POST** call to **`/{{{Phone-Number-ID}}/messages`** and attach a message object with `type = "text"`. Then, add a `text object`.

For more information about the `Text Object` structure, see [Text object](#fa59d67b-dc6f-446a-a0fd-f97537afbd2e).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendTextMessage> sendTextMessageAsync(
    final SendTextMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTextMessageRequest`](../../doc/models/send-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendTextMessage`](../../doc/models/send-text-message.md)

## Example Usage

```java
SendTextMessageRequest body = new SendTextMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "text",
    new Text.Builder(
        false,
        "text-message-content"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendTextMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Text Message

To send a reply-to text message, make a **POST** call to **`/{{{Phone-Number-ID}}/messages`** and use the **`context.message_id`** field.

Context field is used for specifying to which previous message (**`context.message_id`**) you are replying to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |

For more information about the `Text Object` structure, see [Text object](#fa59d67b-dc6f-446a-a0fd-f97537afbd2e).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToTextMessage> sendReplyToTextMessageAsync(
    final SendReplyToTextMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToTextMessageRequest`](../../doc/models/send-reply-to-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToTextMessage`](../../doc/models/send-reply-to-text-message.md)

## Example Usage

```java
SendReplyToTextMessageRequest body = new SendReplyToTextMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "text",
    new Text.Builder(
        false,
        "<TEXT_MSG_CONTENT>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToTextMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Text Message With Preview URL

```java
CompletableFuture<SendTextMessageWithPreviewURL> sendTextMessageWithPreviewURLAsync(
    final SendTextMessageWithPreviewURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTextMessageWithPreviewURLRequest`](../../doc/models/send-text-message-with-preview-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendTextMessageWithPreviewURL`](../../doc/models/send-text-message-with-preview-url.md)

## Example Usage

```java
SendTextMessageWithPreviewURLRequest body = new SendTextMessageWithPreviewURLRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    new Text.Builder(
        true,
        "Please visit https://youtu.be/hpltvTEiRrY to inspire your day!"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendTextMessageWithPreviewURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply With Reaction Message

To send reaction messages, make a **POST** call to `/PHONE_NUMBER_ID/messages` and attach a message object with `type = reaction`. Then, add a **`reaction`** object.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send a reply with a reaction, set this string value to `"reaction"`. |
| **`reaction`** | **Required**. <br/> The [reaction object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#reaction-object) you are using for your reply. |

If the previous message is more than 30 days old or doesn't correspond to any message in the conversation, the reaction message will not be delivered and you will receive a Webhook with the code `131009`.

```java
CompletableFuture<SendReplyWithReactionMessage> sendReplyWithReactionMessageAsync(
    final SendReplyWithReactionMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyWithReactionMessageRequest`](../../doc/models/send-reply-with-reaction-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyWithReactionMessage`](../../doc/models/send-reply-with-reaction-message.md)

## Example Usage

```java
SendReplyWithReactionMessageRequest body = new SendReplyWithReactionMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "reaction",
    new Reaction.Builder(
        "<WAM_ID>",
        "<EMOJI>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyWithReactionMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "<PHONE_NUMBER>",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLM..."
    }
  ]
}
```


# Send Image Message by ID

To send a reply to an image message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Then add a corresponding `image object`.

Send an image message to your customers using link or media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendImageMessageByID> sendImageMessageByIDAsync(
    final SendImageMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendImageMessageByIDRequest`](../../doc/models/send-image-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendImageMessageByID`](../../doc/models/send-image-message-by-id.md)

## Example Usage

```java
SendImageMessageByIDRequest body = new SendImageMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "image",
    new Image.Builder(
        "<IMAGE_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendImageMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Image Message by ID

To send a reply-to image message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Add the `image.id` of the image.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "image".|
| **`image.id`** | Specifies the ID of the image you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToImageMessageByID> sendReplyToImageMessageByIDAsync(
    final SendReplyToImageMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToImageMessageByIDRequest`](../../doc/models/send-reply-to-image-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToImageMessageByID`](../../doc/models/send-reply-to-image-message-by-id.md)

## Example Usage

```java
SendReplyToImageMessageByIDRequest body = new SendReplyToImageMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "image",
    new Image.Builder(
        "<IMAGE_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToImageMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Image Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Then, be sure to include the link to the image.

Send an audio message to your customers using a link to an image file.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

```java
CompletableFuture<SendImageMessageByURL> sendImageMessageByURLAsync(
    final SendImageMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendImageMessageByURLRequest`](../../doc/models/send-image-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendImageMessageByURL`](../../doc/models/send-image-message-by-url.md)

## Example Usage

```java
SendImageMessageByURLRequest body = new SendImageMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "image",
    new Image2.Builder(
        "http(s)://image-url"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendImageMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Image Message by URL

To send an image link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `image`. Then, be sure to include the link to the image.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "image".|
| **`image.link`** | Specifies the link of the image you are using for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToImageMessageByURL> sendReplyToImageMessageByURLAsync(
    final SendReplyToImageMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToImageMessageByURLRequest`](../../doc/models/send-reply-to-image-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToImageMessageByURL`](../../doc/models/send-reply-to-image-message-by-url.md)

## Example Usage

```java
SendReplyToImageMessageByURLRequest body = new SendReplyToImageMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "image",
    new Image2.Builder(
        "http(s)://image-url"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToImageMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Audio Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `audio`. Then, add the corresponding `audio object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send an audio message to your customers using the media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendAudioMessageByID> sendAudioMessageByIDAsync(
    final SendAudioMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendAudioMessageByIDRequest`](../../doc/models/send-audio-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendAudioMessageByID`](../../doc/models/send-audio-message-by-id.md)

## Example Usage

```java
SendAudioMessageByIDRequest body = new SendAudioMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "audio",
    new Audio.Builder(
        "<AUDIO_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendAudioMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Audio Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `audio`. Then, add the corresponding `audio object` ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "audio".|
| **`audio.id`** | Specifies the ID of the media object you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToAudioMessageByID> sendReplyToAudioMessageByIDAsync(
    final SendReplyToAudioMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToAudioMessageByIDRequest`](../../doc/models/send-reply-to-audio-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToAudioMessageByID`](../../doc/models/send-reply-to-audio-message-by-id.md)

## Example Usage

```java
SendReplyToAudioMessageByIDRequest body = new SendReplyToAudioMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "audio",
    new Audio.Builder(
        "<AUDIO_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToAudioMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Audio Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `audio`. Be sure to include the link to the audio.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send an audio message to your customers using link from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendAudioMessageByURL> sendAudioMessageByURLAsync(
    final SendAudioMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendAudioMessageByURLRequest`](../../doc/models/send-audio-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendAudioMessageByURL`](../../doc/models/send-audio-message-by-url.md)

## Example Usage

```java
SendAudioMessageByURLRequest body = new SendAudioMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "audio",
    new Audio2.Builder(
        "http(s)://audio-url"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendAudioMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Audio Message by URL

To send an audio link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `image`. Then, be sure to include the link to the audio.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "audio".|
| **`audio.link`** | Specifies the link of the image you are using for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToAudioMessageByURL> sendReplyToAudioMessageByURLAsync(
    final SendReplyToAudioMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToAudioMessageByURLRequest`](../../doc/models/send-reply-to-audio-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToAudioMessageByURL`](../../doc/models/send-reply-to-audio-message-by-url.md)

## Example Usage

```java
SendReplyToAudioMessageByURLRequest body = new SendReplyToAudioMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "audio",
    new Audio2.Builder(
        "http(s)://audio-url"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToAudioMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Document Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `document`. Then, add the corresponding `document object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendDocumentMessageByID> sendDocumentMessageByIDAsync(
    final SendDocumentMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDocumentMessageByIDRequest`](../../doc/models/send-document-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendDocumentMessageByID`](../../doc/models/send-document-message-by-id.md)

## Example Usage

```java
SendDocumentMessageByIDRequest body = new SendDocumentMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "document",
    new Document.Builder(
        "<DOCUMENT_OBJECT_ID>",
        "<DOCUMENT_CAPTION_TO_SEND>",
        "<DOCUMENT_FILENAME>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendDocumentMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Document Message by ID

To send a reply to document message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `document`. Then, add the corresponding `document object` ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "document".|
| **`document.id`** | Specifies the ID of the document object you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToDocumentMessageByID> sendReplyToDocumentMessageByIDAsync(
    final SendReplyToDocumentMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToDocumentMessageByIDRequest`](../../doc/models/send-reply-to-document-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToDocumentMessageByID`](../../doc/models/send-reply-to-document-message-by-id.md)

## Example Usage

```java
SendReplyToDocumentMessageByIDRequest body = new SendReplyToDocumentMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "document",
    new Document.Builder(
        "<DOCUMENT_OBJECT_ID>",
        "<DOCUMENT_CAPTION_TO_SEND>",
        "<DOCUMENT_FILENAME>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToDocumentMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Document Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `document`. Then, include the link to the document.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendDocumentMessageByURL> sendDocumentMessageByURLAsync(
    final SendDocumentMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDocumentMessageByURLRequest`](../../doc/models/send-document-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendDocumentMessageByURL`](../../doc/models/send-document-message-by-url.md)

## Example Usage

```java
SendDocumentMessageByURLRequest body = new SendDocumentMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "document",
    new Document2.Builder(
        "<http(s)://document-url>",
        "<DOCUMENT_CAPTION_TEXT>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendDocumentMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Document Message by URL

To send a document link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `document`. Then, be sure to include the link to the document.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "document".|
| **`document.link`** | Specifies the link of the document you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToDocumentMessageByURL> sendReplyToDocumentMessageByURLAsync(
    final SendReplyToDocumentMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToDocumentMessageByURLRequest`](../../doc/models/send-reply-to-document-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToDocumentMessageByURL`](../../doc/models/send-reply-to-document-message-by-url.md)

## Example Usage

```java
SendReplyToDocumentMessageByURLRequest body = new SendReplyToDocumentMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "document",
    new Document2.Builder(
        "<http(s)://document-url>",
        "<DOCUMENT_CAPTION_TEXT>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToDocumentMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Sticker Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `sticker`. Then, add the corresponding **`sticker`** object ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a sticker message to your customers using the media ID uploaded from media endpoint.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Always use `"whatsapp"`.
| **`type`** | **Required**<br/> Specifies the media type. Use `"sticker"`.|
| **`sticker.id`** | Specifies the ID of the sticker object you are sending. |

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendStickerMessageByID> sendStickerMessageByIDAsync(
    final SendStickerMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendStickerMessageByIDRequest`](../../doc/models/send-sticker-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendStickerMessageByID`](../../doc/models/send-sticker-message-by-id.md)

## Example Usage

```java
SendStickerMessageByIDRequest body = new SendStickerMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "sticker",
    new Sticker.Builder(
        "<MEDIA_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendStickerMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Sticker Message by ID

To send a reply to sticker message, make a **POST** call to **/{{Phone-Number-ID}}/messages** and attach a media object with type = sticker. Then, add the corresponding sticker object ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use `"sticker"`.|
| **`sticker.id`** | Specifies the ID of the sticker object you are sending. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToStickerMessageByID> sendReplyToStickerMessageByIDAsync(
    final SendReplyToStickerMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToStickerMessageByIDRequest`](../../doc/models/send-reply-to-sticker-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToStickerMessageByID`](../../doc/models/send-reply-to-sticker-message-by-id.md)

## Example Usage

```java
SendReplyToStickerMessageByIDRequest body = new SendReplyToStickerMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "sticker",
    new Sticker.Builder(
        "<MEDIA_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToStickerMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Sticker Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `sticker`. Then, add a link to the corresponding `sticker` file.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a sticker message to your customers using link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendStickerMessageByURL> sendStickerMessageByURLAsync(
    final SendStickerMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendStickerMessageByURLRequest`](../../doc/models/send-sticker-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendStickerMessageByURL`](../../doc/models/send-sticker-message-by-url.md)

## Example Usage

```java
SendStickerMessageByURLRequest body = new SendStickerMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "sticker",
    new Sticker2.Builder(
        "<http(s)://sticker-url>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendStickerMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Sticker Message by URL

To send a sticker link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `sticker`. Then, be sure to include the link to the sticker.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "sticker".|
| **`sticker.link`** | Specifies the link of the sticker you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToStickerMessageByURL> sendReplyToStickerMessageByURLAsync(
    final SendReplyToStickerMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToStickerMessageByURLRequest`](../../doc/models/send-reply-to-sticker-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToStickerMessageByURL`](../../doc/models/send-reply-to-sticker-message-by-url.md)

## Example Usage

```java
SendReplyToStickerMessageByURLRequest body = new SendReplyToStickerMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "sticker",
    new Sticker2.Builder(
        "<http(s)://sticker-url>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToStickerMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Video Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `video`. Then, add a corresponding `video object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a video message to your customers using the media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendVideoMessageByID> sendVideoMessageByIDAsync(
    final SendVideoMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendVideoMessageByIDRequest`](../../doc/models/send-video-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendVideoMessageByID`](../../doc/models/send-video-message-by-id.md)

## Example Usage

```java
SendVideoMessageByIDRequest body = new SendVideoMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "video",
    new Video.Builder(
        "<VIDEO_CAPTION_TEXT>",
        "<VIDEO_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendVideoMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Video Message by ID

To send a reply to video message, make a **POST** call to **/{{Phone-Number-ID}}/messages** and attach a media object with type = "video". Then, add the corresponding video object ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "video".|
| **`video.id`** | Specifies the ID of the video object you are sending. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Sends a video message as a reply to using the media ID uploaded from the /media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToVideoMessageByID> sendReplyToVideoMessageByIDAsync(
    final SendReplyToVideoMessageByIDRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToVideoMessageByIDRequest`](../../doc/models/send-reply-to-video-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToVideoMessageByID`](../../doc/models/send-reply-to-video-message-by-id.md)

## Example Usage

```java
SendReplyToVideoMessageByIDRequest body = new SendReplyToVideoMessageByIDRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "video",
    new Video.Builder(
        "<VIDEO_CAPTION_TEXT>",
        "<VIDEO_OBJECT_ID>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToVideoMessageByIDAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Video Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `video`. Then, add a link to the video.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a video message to your customers using a link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendVideoMessageByURL> sendVideoMessageByURLAsync(
    final SendVideoMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendVideoMessageByURLRequest`](../../doc/models/send-video-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendVideoMessageByURL`](../../doc/models/send-video-message-by-url.md)

## Example Usage

```java
SendVideoMessageByURLRequest body = new SendVideoMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "video",
    new Video2.Builder(
        "<http(s)://video-url>",
        "<VIDEO_CAPTION_TEXT>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendVideoMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Video Message by URL

To send a video link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `video`. Then, be sure to include the link to the video.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "video".|
| **`video.link`** | Specifies the link to the video you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```java
CompletableFuture<SendReplyToVideoMessageByURL> sendReplyToVideoMessageByURLAsync(
    final SendReplyToVideoMessageByURLRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToVideoMessageByURLRequest`](../../doc/models/send-reply-to-video-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToVideoMessageByURL`](../../doc/models/send-reply-to-video-message-by-url.md)

## Example Usage

```java
SendReplyToVideoMessageByURLRequest body = new SendReplyToVideoMessageByURLRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
    )
    .build(),
    "video",
    new Video2.Builder(
        "<http(s)://video-url>",
        "<VIDEO_CAPTION_TEXT>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToVideoMessageByURLAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Contact Message

To send contact messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type: **`contact`**. Then, add a [contacts object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#contacts-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendContactMessage> sendContactMessageAsync(
    final SendContactMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendContactMessageRequest`](../../doc/models/send-contact-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendContactMessage`](../../doc/models/send-contact-message.md)

## Example Usage

```java
SendContactMessageRequest body = new SendContactMessageRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    "contacts",
    Arrays.asList(
        new Contact25.Builder(
            Arrays.asList(
                new Address.Builder(
                    "<ADDRESS_STREET>",
                    "<ADDRESS_CITY>",
                    "<ADDRESS_STATE>",
                    "<ADDRESS_ZIP>",
                    "<ADDRESS_COUNTRY>",
                    "<ADDRESS_COUNTRY_CODE>",
                    "<HOME|WORK>"
                )
                .build()
            ),
            "<CONTACT_BIRTHDAY>",
            Arrays.asList(
                new Email.Builder(
                    "<CONTACT_EMAIL>",
                    "<WORK|HOME>"
                )
                .build()
            ),
            new Name.Builder(
                "<CONTACT_FORMATTED_NAME>",
                "<CONTACT_FIRST_NAME>",
                "<CONTACT_LAST_NAME>",
                "<CONTACT_MIDDLE_NAME>",
                "<CONTACT_SUFFIX>",
                "<CONTACT_PREFIX>"
            )
            .build(),
            new Org.Builder(
                "<CONTACT_ORG_COMPANY>",
                "<CONTACT_ORG_DEPARTMENT>",
                "<CONTACT_ORG_TITLE>"
            )
            .build(),
            Arrays.asList(
                new Phone.Builder(
                    "<CONTACT_PHONE>",
                    "<CONTACT_WA_ID>",
                    "<HOME|WORK>"
                )
                .build()
            ),
            Arrays.asList(
                new Url.Builder(
                    "<CONTACT_URL>",
                    "<HOME|WORK>"
                )
                .build()
            )
        )
        .build()
    )
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendContactMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Contact Message

To send contact messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type: **`contact`**. Then, add a [contacts object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#contacts-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendReplyToContactMessage> sendReplyToContactMessageAsync(
    final SendReplyToContactMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToContactMessageRequest`](../../doc/models/send-reply-to-contact-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToContactMessage`](../../doc/models/send-reply-to-contact-message.md)

## Example Usage

```java
SendReplyToContactMessageRequest body = new SendReplyToContactMessageRequest.Builder(
    "whatsapp",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "contacts",
    Arrays.asList(
        new Contact25.Builder(
            Arrays.asList(
                new Address.Builder(
                    "<ADDRESS_STREET>",
                    "<ADDRESS_CITY>",
                    "<ADDRESS_STATE>",
                    "<ADDRESS_ZIP>",
                    "<ADDRESS_COUNTRY>",
                    "<ADDRESS_COUNTRY_CODE>",
                    "<HOME|WORK>"
                )
                .build()
            ),
            "<CONTACT_BIRTHDAY>",
            Arrays.asList(
                new Email.Builder(
                    "<CONTACT_EMAIL>",
                    "<WORK|HOME>"
                )
                .build()
            ),
            new Name.Builder(
                "<CONTACT_FORMATTED_NAME>",
                "<CONTACT_FIRST_NAME>",
                "<CONTACT_LAST_NAME>",
                "<CONTACT_MIDDLE_NAME>",
                "<CONTACT_SUFFIX>",
                "<CONTACT_PREFIX>"
            )
            .build(),
            new Org.Builder(
                "<CONTACT_ORG_COMPANY>",
                "<CONTACT_ORG_DEPARTMENT>",
                "<CONTACT_ORG_TITLE>"
            )
            .build(),
            Arrays.asList(
                new Phone.Builder(
                    "<CONTACT_PHONE>",
                    "<CONTACT_WA_ID>",
                    "<HOME|WORK>"
                )
                .build()
            ),
            Arrays.asList(
                new Url.Builder(
                    "<CONTACT_URL>",
                    "<HOME|WORK>"
                )
                .build()
            )
        )
        .build()
    )
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToContactMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Location Message

To send location messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `location`. Then, add a location object.

For more information on the structure of `Location Object`, see [Location Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#location-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendLocationMessages> sendLocationMessageAsync(
    final SendLocationMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendLocationMessageRequest`](../../doc/models/send-location-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendLocationMessages`](../../doc/models/send-location-messages.md)

## Example Usage

```java
SendLocationMessageRequest body = new SendLocationMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "location",
    new Location.Builder(
        "<LOCATION_LATITUDE>",
        "<LOCATION_LONGITUDE>",
        "<LOCATION_NAME>",
        "<LOCATION_ADDRESS>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendLocationMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Location Message

To send location messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `location`. Then, add a location object.

For more information on the structure of `Location Object`, see [Location Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#location-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendReplyToLocationMessage> sendReplyToLocationMessageAsync(
    final SendReplyToLocationMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToLocationMessageRequest`](../../doc/models/send-reply-to-location-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToLocationMessage`](../../doc/models/send-reply-to-location-message.md)

## Example Usage

```java
SendReplyToLocationMessageRequest body = new SendReplyToLocationMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "location",
    new Location.Builder(
        "<LOCATION_LATITUDE>",
        "<LOCATION_LONGITUDE>",
        "<LOCATION_NAME>",
        "<LOCATION_ADDRESS>"
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToLocationMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Text

You need to create a message template before you can send one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation#step-1--create-template-using-the-whatsapp-manager) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a text-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendMessageTemplateText> sendMessageTemplateTextAsync(
    final SendMessageTemplateTextRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateTextRequest`](../../doc/models/send-message-template-text-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendMessageTemplateText`](../../doc/models/send-message-template-text.md)

## Example Usage

```java
SendMessageTemplateTextRequest body = new SendMessageTemplateTextRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template1.Builder(
        "template-name",
        new Language.Builder(
            "language-and-locale-code"
        )
        .build(),
        Arrays.asList(
            new Component.Builder(
                "body",
                Arrays.asList(
                    new Parameter.Builder(
                        "text"
                    )
                    .text("text-string")
                    .build(),
                    new Parameter.Builder(
                        "currency"
                    )
                    .currency(new Currency.Builder(
                            "$100.99",
                            "USD",
                            100990
                        )
                        .build())
                    .build(),
                    new Parameter.Builder(
                        "date_time"
                    )
                    .dateTime(new DateTime.Builder(
                            "February 25, 1977",
                            5,
                            1977,
                            2,
                            25,
                            15,
                            33,
                            "GREGORIAN"
                        )
                        .build())
                    .build()
                )
            )
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendMessageTemplateTextAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Media

Media message templates allow you to send media content as a header component beyond text template with parameters in the body component. Before sending a message template, you need to create one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a media-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Media-Based message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendMessageTemplateMedia> sendMessageTemplateMediaAsync(
    final SendMessageTemplateMediaRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateMediaRequest`](../../doc/models/send-message-template-media-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendMessageTemplateMedia`](../../doc/models/send-message-template-media.md)

## Example Usage

```java
SendMessageTemplateMediaRequest body = new SendMessageTemplateMediaRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template2.Builder(
        "template-name",
        new Language.Builder(
            "language-and-locale-code"
        )
        .build(),
        Arrays.asList(
            new Component1.Builder(
                "header",
                Arrays.asList(
                    new Parameter1.Builder(
                        "image"
                    )
                    .image(new Image2.Builder(
                            "http(s)://the-image-url"
                        )
                        .build())
                    .build()
                )
            )
            .build(),
            new Component1.Builder(
                "body",
                Arrays.asList(
                    new Parameter1.Builder(
                        "text"
                    )
                    .text("text-string")
                    .build(),
                    new Parameter1.Builder(
                        "currency"
                    )
                    .currency(new Currency.Builder(
                            "$100.99",
                            "USD",
                            100990
                        )
                        .build())
                    .build(),
                    new Parameter1.Builder(
                        "date_time"
                    )
                    .dateTime(new DateTime.Builder(
                            "February 25, 1977",
                            5,
                            1977,
                            2,
                            25,
                            15,
                            33,
                            "GREGORIAN"
                        )
                        .build())
                    .build()
                )
            )
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendMessageTemplateMediaAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Interactive

Before sending a message template, you need to create one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) for more information. If your account is not verified yet, you can use one of our [pre-approved templates](https://www.facebook.com/business/help/722393685250070).

To send an interactive message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with `type=template`. Then, add a template object with your chosen button.

Interactive message templates expand the content you can send recipients beyond the standard message template and media messages template types to include interactive buttons using the components object. There are two types of predefined buttons offered:

* Call-to-Action — Allows your customer to call a phone number and visit a website.
* Quick Reply — Allows your customer to return a simple text message.

These buttons can be attached to text messages or media messages. Once your interactive message templates have been created and approved, you can use them in notification messages as well as customer service/care messages.

## Message Objects

Interactive message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```java
CompletableFuture<SendInteractiveMessageTemplate> sendMessageTemplateInteractiveAsync(
    final SendMessageTemplateInteractiveRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateInteractiveRequest`](../../doc/models/send-message-template-interactive-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendInteractiveMessageTemplate`](../../doc/models/send-interactive-message-template.md)

## Example Usage

```java
SendMessageTemplateInteractiveRequest body = new SendMessageTemplateInteractiveRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template3.Builder(
        "template-name",
        new Language.Builder(
            "language-and-locale-code"
        )
        .build(),
        Arrays.asList(
            new Component2.Builder(
                "header",
                Arrays.asList(
                    new Parameter2.Builder(
                        "image"
                    )
                    .image(new Image2.Builder(
                            "http(s)://the-image-url"
                        )
                        .build())
                    .build()
                )
            )
            .build(),
            new Component2.Builder(
                "body",
                Arrays.asList(
                    new Parameter2.Builder(
                        "text"
                    )
                    .text("text-string")
                    .build(),
                    new Parameter2.Builder(
                        "currency"
                    )
                    .currency(new Currency.Builder(
                            "$100.99",
                            "USD",
                            100990
                        )
                        .build())
                    .build(),
                    new Parameter2.Builder(
                        "date_time"
                    )
                    .dateTime(new DateTime.Builder(
                            "February 25, 1977",
                            5,
                            1977,
                            2,
                            25,
                            15,
                            33,
                            "GREGORIAN"
                        )
                        .build())
                    .build()
                )
            )
            .build(),
            new Component2.Builder(
                "button",
                Arrays.asList(
                    new Parameter2.Builder(
                        "payload"
                    )
                    .payload("aGlzIHRoaXMgaXMgY29v")
                    .build()
                )
            )
            .subType("quick_reply")
            .index("0")
            .build(),
            new Component2.Builder(
                "button",
                Arrays.asList(
                    new Parameter2.Builder(
                        "payload"
                    )
                    .payload("9rwnB8RbYmPF5t2Mn09x4h")
                    .build()
                )
            )
            .subType("quick_reply")
            .index("1")
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendMessageTemplateInteractiveAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send List Message

To send a list message, make a **POST** call to `/messages` and attach a message object with **`type`** = `interactive`. Then, set the **`type`** of the `interactive` object = **`list`**. Finally, include the corresponding **`interactive`** object.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

```java
CompletableFuture<SendListMessage> sendListMessageAsync(
    final SendListMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendListMessageRequest`](../../doc/models/send-list-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendListMessage`](../../doc/models/send-list-message.md)

## Example Usage

```java
SendListMessageRequest body = new SendListMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "interactive",
    new Interactive.Builder(
        "list",
        new Header.Builder(
            "text",
            "<HEADER_TEXT>"
        )
        .build(),
        new Body.Builder(
            "<BODY_TEXT>"
        )
        .build(),
        new Footer.Builder(
            "<FOOTER_TEXT>"
        )
        .build(),
        new Action.Builder(
            "<BUTTON_TEXT>",
            Arrays.asList(
                new Section.Builder(
                    "<LIST_SECTION_1_TITLE>",
                    Arrays.asList(
                        new Row.Builder(
                            "<LIST_SECTION_1_ROW_1_ID>",
                            "<SECTION_1_ROW_1_TITLE>",
                            "<SECTION_1_ROW_1_DESC>"
                        )
                        .build(),
                        new Row.Builder(
                            "<LIST_SECTION_1_ROW_2_ID>",
                            "<SECTION_1_ROW_2_TITLE>",
                            "<SECTION_1_ROW_2_DESC>"
                        )
                        .build()
                    )
                )
                .build(),
                new Section.Builder(
                    "<LIST_SECTION_2_TITLE>",
                    Arrays.asList(
                        new Row.Builder(
                            "<LIST_SECTION_2_ROW_1_ID>",
                            "<SECTION_2_ROW_1_TITLE>",
                            "<SECTION_2_ROW_1_DESC>"
                        )
                        .build(),
                        new Row.Builder(
                            "<LIST_SECTION_2_ROW_2_ID>",
                            "<SECTION_2_ROW_2_TITLE>",
                            "<SECTION_2_ROW_2_DESC>"
                        )
                        .build()
                    )
                )
                .build()
            )
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendListMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply to List Message

To send a list message, make a **POST** call to `/messages` and attach a message object with **`type`** = `interactive`. Then, set the **`type`** of the `interactive` object = **`list`**. Finally, include the corresponding **`interactive`** object.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

```java
CompletableFuture<SendReplyToListMessage> sendReplyToListMessageAsync(
    final SendReplyToListMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToListMessageRequest`](../../doc/models/send-reply-to-list-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyToListMessage`](../../doc/models/send-reply-to-list-message.md)

## Example Usage

```java
SendReplyToListMessageRequest body = new SendReplyToListMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    new Context.Builder(
        "<MSGID_OF_PREV_MSG>"
    )
    .build(),
    "interactive",
    new Interactive.Builder(
        "list",
        new Header.Builder(
            "text",
            "<HEADER_TEXT>"
        )
        .build(),
        new Body.Builder(
            "<BODY_TEXT>"
        )
        .build(),
        new Footer.Builder(
            "<FOOTER_TEXT>"
        )
        .build(),
        new Action.Builder(
            "<BUTTON_TEXT>",
            Arrays.asList(
                new Section.Builder(
                    "<LIST_SECTION_1_TITLE>",
                    Arrays.asList(
                        new Row.Builder(
                            "<LIST_SECTION_1_ROW_1_ID>",
                            "<SECTION_1_ROW_1_TITLE>",
                            "<SECTION_1_ROW_1_DESC>"
                        )
                        .build(),
                        new Row.Builder(
                            "<LIST_SECTION_1_ROW_2_ID>",
                            "<SECTION_1_ROW_2_TITLE>",
                            "<SECTION_1_ROW_2_DESC>"
                        )
                        .build()
                    )
                )
                .build(),
                new Section.Builder(
                    "<LIST_SECTION_2_TITLE>",
                    Arrays.asList(
                        new Row.Builder(
                            "<LIST_SECTION_2_ROW_1_ID>",
                            "<SECTION_2_ROW_1_TITLE>",
                            "<SECTION_2_ROW_1_DESC>"
                        )
                        .build(),
                        new Row.Builder(
                            "<LIST_SECTION_2_ROW_2_ID>",
                            "<SECTION_2_ROW_2_TITLE>",
                            "<SECTION_2_ROW_2_DESC>"
                        )
                        .build()
                    )
                )
                .build()
            )
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyToListMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply Button

To send interactive messages, make a **POST** call to `/PHONE_NUMBER_ID/messages`(see [Get Phone Number](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers)) and attach a message object with **`type`**\=`interactive`. Then, add an **`interactive object`**.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

## Response

A successful response includes an object with an identifier prefixed with wamid. Use the ID listed after wamid to track your message status.

```java
CompletableFuture<SendReplyButton> sendReplyButtonAsync(
    final SendReplyButtonRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyButtonRequest`](../../doc/models/send-reply-button-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendReplyButton`](../../doc/models/send-reply-button.md)

## Example Usage

```java
SendReplyButtonRequest body = new SendReplyButtonRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "interactive",
    new Interactive2.Builder(
        "button",
        new Body.Builder(
            "<BUTTON_TEXT>"
        )
        .build(),
        new Action2.Builder(
            Arrays.asList(
                new Button.Builder(
                    "reply",
                    new Reply.Builder(
                        "<UNIQUE_BUTTON_ID_1>",
                        "<BUTTON_TITLE_1>"
                    )
                    .build()
                )
                .build(),
                new Button.Builder(
                    "reply",
                    new Reply.Builder(
                        "<UNIQUE_BUTTON_ID_2>",
                        "<BUTTON_TITLE_2>"
                    )
                    .build()
                )
                .build()
            )
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendReplyButtonAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "PHONE_NUMBER",
      "wa_id": "WHATSAPP_ID"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Mark Message as Read

When you receive an incoming message from Webhooks, you could use messages endpoint to change the status of it to read.  
We recommend marking incoming messages as read within 30 days of receipt.  
**Note**: you cannot mark outgoing messages you sent as read.

You need to obtain the **`message_id`** of the incoming message from Webhooks.

For a more in depth guide for marking messages as read, see [Guide: Mark Messages as Read](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/mark-message-as-read).

```java
CompletableFuture<MarkMessageAsRead> markMessageAsReadAsync(
    final MarkMessageAsReadRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MarkMessageAsReadRequest`](../../doc/models/mark-message-as-read-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`MarkMessageAsRead`](../../doc/models/mark-message-as-read.md)

## Example Usage

```java
MarkMessageAsReadRequest body = new MarkMessageAsReadRequest.Builder(
    "whatsapp",
    "read",
    "<INCOMING_MSG_ID>"
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.markMessageAsReadAsync(body, phoneNumberID).thenAccept(result -> {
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


# Send Single Product Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```java
CompletableFuture<SendSingleProductMessage> sendSingleProductMessageAsync(
    final SendSingleProductMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSingleProductMessageRequest`](../../doc/models/send-single-product-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendSingleProductMessage`](../../doc/models/send-single-product-message.md)

## Example Usage

```java
SendSingleProductMessageRequest body = new SendSingleProductMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "interactive",
    new Interactive3.Builder(
        "product",
        new Body.Builder(
            "<OPTIONAL_BODY_TEXT>"
        )
        .build(),
        new Footer.Builder(
            "<OPTIONAL_FOOTER_TEXT>"
        )
        .build(),
        new Action3.Builder(
            "367025965434465",
            "<ID_TEST_ITEM_1>"
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendSingleProductMessageAsync(body, phoneNumberID).thenAccept(result -> {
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


# Send Multi-Product Message

To send a multi-product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Multi-Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For multi-product messages set this value to `"product_list"` |

```java
CompletableFuture<SendMultiProductMessage> sendMultiProductMessageAsync(
    final SendMultiProductMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMultiProductMessageRequest`](../../doc/models/send-multi-product-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`SendMultiProductMessage`](../../doc/models/send-multi-product-message.md)

## Example Usage

```java
SendMultiProductMessageRequest body = new SendMultiProductMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "interactive",
    new Interactive4.Builder(
        "product_list",
        new Header.Builder(
            "<HEADER_TYPE>",
            "<YOUR_TEXT_HEADER_CONTENT>"
        )
        .build(),
        new Body.Builder(
            "<YOUR_TEXT_BODY_CONTENT>"
        )
        .build(),
        new Footer.Builder(
            "<YOUR_TEXT_FOOTER_CONTENT>"
        )
        .build(),
        new Action4.Builder(
            "146265584024623",
            Arrays.asList(
                new Section2.Builder(
                    "<SECTION1_TITLE>",
                    Arrays.asList(
                        new ProductItem.Builder(
                            "<YOUR_PRODUCT1_SKU_IN_CATALOG>"
                        )
                        .build(),
                        new ProductItem.Builder(
                            "<YOUR_SECOND_PRODUCT1_SKU_IN_CATALOG>"
                        )
                        .build()
                    )
                )
                .build(),
                new Section2.Builder(
                    "<SECTION2_TITLE>",
                    Arrays.asList(
                        new ProductItem.Builder(
                            "<YOUR_PRODUCT2_SKU_IN_CATALOG>"
                        )
                        .build(),
                        new ProductItem.Builder(
                            "<YOUR_SECOND_PRODUCT2_SKU_IN_CATALOG>"
                        )
                        .build()
                    )
                )
                .build()
            )
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendMultiProductMessageAsync(body, phoneNumberID).thenAccept(result -> {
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


# Send Catalog Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```java
CompletableFuture<ExampleResponse2> sendCatalogMessageAsync(
    final SendCatalogMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendCatalogMessageRequest`](../../doc/models/send-catalog-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse2`](../../doc/models/example-response-2.md)

## Example Usage

```java
SendCatalogMessageRequest body = new SendCatalogMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "interactive",
    new Interactive5.Builder(
        "catalog_message",
        new Body.Builder(
            "Hello! Thanks for your interest. Ordering is easy. Just visit our catalog and add items to purchase."
        )
        .build(),
        new Action5.Builder(
            "catalog_message",
            new Parameters.Builder(
                "2lc20305pt"
            )
            .build()
        )
        .build(),
        new Footer.Builder(
            "Best grocery deals on WhatsApp!"
        )
        .build()
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendCatalogMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "+16505551234",
      "wa_id": "16505551234"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgARGBI3NDMzMjc2N0VDNUVFNURBQzQA"
    }
  ]
}
```


# Send Catalog Template Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```java
CompletableFuture<ExampleResponse2> sendCatalogTemplateMessageAsync(
    final SendCatalogTemplateMessageRequest body,
    final String phoneNumberID)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendCatalogTemplateMessageRequest`](../../doc/models/send-catalog-template-message-request.md) | Body, Required | - |
| `phoneNumberID` | `String` | Template, Required | - |

## Response Type

[`ExampleResponse2`](../../doc/models/example-response-2.md)

## Example Usage

```java
SendCatalogTemplateMessageRequest body = new SendCatalogTemplateMessageRequest.Builder(
    "whatsapp",
    "individual",
    "{{Recipient-Phone-Number}}",
    "template",
    new Template4.Builder(
        "intro_catalog_offer",
        new Language.Builder(
            "en_US"
        )
        .build(),
        Arrays.asList(
            new Component3.Builder(
                "body",
                Arrays.asList(
                    new Parameters1.Builder(
                        "text"
                    )
                    .text("100")
                    .build(),
                    new Parameters1.Builder(
                        "text"
                    )
                    .text("400")
                    .build(),
                    new Parameters1.Builder(
                        "text"
                    )
                    .text("3")
                    .build()
                )
            )
            .build(),
            new Component3.Builder(
                "button",
                Arrays.asList(
                    new Parameters1.Builder(
                        "action"
                    )
                    .action(new Action6.Builder(
                            "2lc20305pt"
                        )
                        .build())
                    .build()
                )
            )
            .subType("CATALOG")
            .index(0)
            .build()
        )
    )
    .build()
)
.build();

String phoneNumberID = "Phone-Number-ID6";

messagesController.sendCatalogTemplateMessageAsync(body, phoneNumberID).thenAccept(result -> {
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
      "input": "+16505551234",
      "wa_id": "16505551234"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgARGBJCOTY3NDc0NDFDRUI3NTA0Q0UA"
    }
  ]
}
```

