
# Interactive 6

## Structure

`Interactive6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - | Header getHeader() | setHeader(Header header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action7`](../../doc/models/action-7.md) | Required | - | Action7 getAction() | setAction(Action7 action) |

## Example (as JSON)

```json
{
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
```

