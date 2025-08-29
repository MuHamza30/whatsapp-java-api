
# Send Sample Shipping Confirmation Template

## Structure

`SendSampleShippingConfirmationTemplate`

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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```

