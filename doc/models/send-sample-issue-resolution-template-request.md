
# Send Sample Issue Resolution Template Request

## Structure

`SendSampleIssueResolutionTemplateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MessagingProduct` | `String` | Required | - | String getMessagingProduct() | setMessagingProduct(String messagingProduct) |
| `To` | `String` | Required | - | String getTo() | setTo(String to) |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Template` | [`Template8`](../../doc/models/template-8.md) | Required | - | Template8 getTemplate() | setTemplate(Template8 template) |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "type": "template",
  "template": {
    "name": "sample_issue_resolution",
    "language": {
      "code": "en_US",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "*Mr. Jones*"
          }
        ],
        "sub_type": "sub_type8",
        "index": 158
      },
      {
        "type": "button",
        "sub_type": "quick_reply",
        "index": 0,
        "parameters": [
          {
            "type": "text",
            "text": "Yes"
          }
        ]
      },
      {
        "type": "button",
        "sub_type": "quick_reply",
        "index": 1,
        "parameters": [
          {
            "type": "text",
            "text": "No"
          }
        ]
      }
    ]
  }
}
```

