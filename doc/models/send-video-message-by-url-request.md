
# Send Video Message by URL Request

## Structure

`SendVideoMessageByURLRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Video` | [`Video2`](../../doc/models/video-2.md) | Required | - | Video2 getVideo() | setVideo(Video2 video) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "video",
  "video": {
    "link": "<http(s)://video-url>",
    "caption": "<VIDEO_CAPTION_TEXT>"
  }
}
```

