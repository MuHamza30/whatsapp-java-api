
# Send Reply With Reaction Message Request

## Structure

`SendReplyWithReactionMessageRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Reaction` | [`Reaction`](../../doc/models/reaction.md) | Required | - | Reaction getReaction() | setReaction(Reaction reaction) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "reaction",
  "reaction": {
    "message_id": "<WAM_ID>",
    "emoji": "<EMOJI>"
  }
}
```

