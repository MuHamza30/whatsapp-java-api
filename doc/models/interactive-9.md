
# Interactive 9

## Structure

`Interactive9`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - | Header getHeader() | setHeader(Header header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action10`](../../doc/models/action-10.md) | Required | - | Action10 getAction() | setAction(Action10 action) |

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
```

