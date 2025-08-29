
# Send Reply to Sticker Message by ID Request

## Structure

`SendReplyToStickerMessageByIDRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Context` | [`Context`](../../doc/models/context.md) | Required | - | Context getContext() | setContext(Context context) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Sticker` | [`Sticker`](../../doc/models/sticker.md) | Required | - | Sticker getSticker() | setSticker(Sticker sticker) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
  },
  "type": "sticker",
  "sticker": {
    "id": "<MEDIA_OBJECT_ID>"
  }
}
```

