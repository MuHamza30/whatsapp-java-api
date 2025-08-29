
# Send Draft Flow by Name Request

## Structure

`SendDraftFlowByNameRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `RecipientType` | `String` | Required | - | String getRecipientType() | setRecipientType(String recipientType) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Interactive` | [`Interactive6`](../../doc/models/interactive-6.md) | Required | - | Interactive6 getInteractive() | setInteractive(Interactive6 interactive) |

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
      "text": "Not shown in draft mode"
    },
    "body": {
      "text": "Not shown in draft mode"
    },
    "footer": {
      "text": "Not shown in draft mode"
    },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_action": "navigate",
        "flow_token": "<FLOW_TOKEN>",
        "flow_name": "{{Flow-Name}}",
        "flow_cta": "Not shown in draft mode",
        "mode": "draft",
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

