
# Send Reply to Contact Message Request

## Structure

`SendReplyToContactMessageRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Context` | [`Context`](../../doc/models/context.md) | Required | - | Context getContext() | setContext(Context context) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Contacts` | [`List<Contact25>`](../../doc/models/contact-25.md) | Required | - | List<Contact25> getContacts() | setContacts(List<Contact25> contacts) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_PREV_MSG>"
  },
  "type": "contacts",
  "contacts": [
    {
      "addresses": [
        {
          "street": "<ADDRESS_STREET>",
          "city": "<ADDRESS_CITY>",
          "state": "<ADDRESS_STATE>",
          "zip": "<ADDRESS_ZIP>",
          "country": "<ADDRESS_COUNTRY>",
          "country_code": "<ADDRESS_COUNTRY_CODE>",
          "type": "<HOME|WORK>"
        }
      ],
      "birthday": "<CONTACT_BIRTHDAY>",
      "emails": [
        {
          "email": "<CONTACT_EMAIL>",
          "type": "<WORK|HOME>"
        }
      ],
      "name": {
        "formatted_name": "<CONTACT_FORMATTED_NAME>",
        "first_name": "<CONTACT_FIRST_NAME>",
        "last_name": "<CONTACT_LAST_NAME>",
        "middle_name": "<CONTACT_MIDDLE_NAME>",
        "suffix": "<CONTACT_SUFFIX>",
        "prefix": "<CONTACT_PREFIX>"
      },
      "org": {
        "company": "<CONTACT_ORG_COMPANY>",
        "department": "<CONTACT_ORG_DEPARTMENT>",
        "title": "<CONTACT_ORG_TITLE>"
      },
      "phones": [
        {
          "phone": "<CONTACT_PHONE>",
          "wa_id": "<CONTACT_WA_ID>",
          "type": "<HOME|WORK>"
        }
      ],
      "urls": [
        {
          "url": "<CONTACT_URL>",
          "type": "<HOME|WORK>"
        }
      ]
    }
  ]
}
```

