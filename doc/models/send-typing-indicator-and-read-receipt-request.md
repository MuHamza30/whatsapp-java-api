
# Send Typing Indicator and Read Receipt Request

## Structure

`SendTypingIndicatorAndReadReceiptRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `MessageId` | `String` | Required | - | String getMessageId() | setMessageId(String messageId) |
| `TypingIndicator` | [`TypingIndicator`](../../doc/models/typing-indicator.md) | Required | - | TypingIndicator getTypingIndicator() | setTypingIndicator(TypingIndicator typingIndicator) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "status": "read",
  "message_id": "<WHATSAPP_MESSAGE_ID>",
  "typing_indicator": {
    "type": "text"
  }
}
```

