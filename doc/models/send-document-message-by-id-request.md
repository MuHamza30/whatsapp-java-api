
# Send Document Message by ID Request

## Structure

`SendDocumentMessageByIDRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Document` | [`Document`](../../doc/models/document.md) | Required | - | Document getDocument() | setDocument(Document document) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "document",
  "document": {
    "id": "<DOCUMENT_OBJECT_ID>",
    "caption": "<DOCUMENT_CAPTION_TO_SEND>",
    "filename": "<DOCUMENT_FILENAME>"
  }
}
```

