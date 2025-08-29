
# Send Text Message With Preview URL Request

## Structure

`SendTextMessageWithPreviewURLRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Text` | [`Text`](../../doc/models/text.md) | Required | - | Text getText() | setText(Text text) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "text": {
    "preview_url": true,
    "body": "Please visit https://youtu.be/hpltvTEiRrY to inspire your day!"
  }
}
```

