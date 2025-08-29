
# Action 7

## Structure

`Action7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Parameters` | [`Parameters2`](../../doc/models/parameters-2.md) | Required | - | Parameters2 getParameters() | setParameters(Parameters2 parameters) |

## Example (as JSON)

```json
{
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
```

