
# Mark Message as Read Request

## Structure

`MarkMessageAsReadRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `MessageId` | `String` | Required | - | String getMessageId() | setMessageId(String messageId) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "status": "read",
  "message_id": "<INCOMING_MSG_ID>"
}
```

