
# Send Reply to Location Message Request

## Structure

`SendReplyToLocationMessageRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Context` | [`Context`](../../doc/models/context.md) | Required | - | Context getContext() | setContext(Context context) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - | Location getLocation() | setLocation(Location location) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_PREV_MSG>"
  },
  "type": "location",
  "location": {
    "latitude": "<LOCATION_LATITUDE>",
    "longitude": "<LOCATION_LONGITUDE>",
    "name": "<LOCATION_NAME>",
    "address": "<LOCATION_ADDRESS>"
  }
}
```

