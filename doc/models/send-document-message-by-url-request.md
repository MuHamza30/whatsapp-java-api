
# Send Document Message by URL Request

## Structure

`SendDocumentMessageByURLRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Document` | [`Document2`](../../doc/models/document-2.md) | Required | - | Document2 getDocument() | setDocument(Document2 document) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "document",
  "document": {
    "link": "<http(s)://document-url>",
    "caption": "<DOCUMENT_CAPTION_TEXT>"
  }
}
```

