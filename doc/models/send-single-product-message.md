
# Send Single Product Message

## Structure

`SendSingleProductMessage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `Contacts` | [`List<Contact>`](../../doc/models/contact.md) | Required | - | List<Contact> getContacts() | setContacts(List<Contact> contacts) |
| `Messages` | [`List<Message>`](../../doc/models/message.md) | Required | - | List<Message> getMessages() | setMessages(List<Message> messages) |

## Example (as JSON)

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

