
# Send Reply to Image Message by URL Request

## Structure

`SendReplyToImageMessageByURLRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Context` | [`Context`](../../doc/models/context.md) | Required | - | Context getContext() | setContext(Context context) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Image` | [`Image2`](../../doc/models/image-2.md) | Required | - | Image2 getImage() | setImage(Image2 image) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_PREV_MSG>"
  },
  "type": "image",
  "image": {
    "link": "http(s)://image-url"
  }
}
```

