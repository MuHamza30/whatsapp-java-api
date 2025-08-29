
# Interactive 8

## Structure

`Interactive8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - | Header getHeader() | setHeader(Header header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action9`](../../doc/models/action-9.md) | Required | - | Action9 getAction() | setAction(Action9 action) |

## Example (as JSON)

```json
{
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
      "flow_name": "{{Flow-Name}}",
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
```

