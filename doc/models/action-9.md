
# Action 9

## Structure

`Action9`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Parameters` | [`Parameters4`](../../doc/models/parameters-4.md) | Required | - | Parameters4 getParameters() | setParameters(Parameters4 parameters) |

## Example (as JSON)

```json
{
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
```

