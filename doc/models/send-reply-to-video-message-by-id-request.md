
# Send Reply to Video Message by ID Request

## Structure

`SendReplyToVideoMessageByIDRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Context` | [`Context`](../../doc/models/context.md) | Required | - | Context getContext() | setContext(Context context) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Video` | [`Video`](../../doc/models/video.md) | Required | - | Video getVideo() | setVideo(Video video) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
  },
  "type": "video",
  "video": {
    "caption": "<VIDEO_CAPTION_TEXT>",
    "id": "<VIDEO_OBJECT_ID>"
  }
}
```

