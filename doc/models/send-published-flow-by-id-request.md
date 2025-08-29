
# Send Published Flow by ID Request

## Structure

`SendPublishedFlowByIDRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Interactive` | [`Interactive9`](../../doc/models/interactive-9.md) | Required | - | Interactive9 getInteractive() | setInteractive(Interactive9 interactive) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "recipient_type": "individual",
  "type": "interactive",
  "interactive": {
    "type": "flow",
    "header": {
      "type": "text",
      "text": "<HEADER_TEXT>"
    },
    "body": {
      "text": "<BODY_TEXT>"
    },
    "footer": {
      "text": "<FOOTER_TEXT>"
    },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_action": "navigate",
        "flow_token": "<FLOW_TOKEN>",
        "flow_id": "{{Flow-ID}}",
        "flow_cta": "Open Flow!",
        "flow_action_payload": {
          "screen": "<SCREEN_ID>",
          "data": {
            "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
          }
        }
      }
    }
  }
}
```

