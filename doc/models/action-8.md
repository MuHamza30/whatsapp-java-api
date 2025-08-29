
# Action 8

## Structure

`Action8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Parameters` | [`Parameters3`](../../doc/models/parameters-3.md) | Required | - | Parameters3 getParameters() | setParameters(Parameters3 parameters) |

## Example (as JSON)

```json
{
  "name": "flow",
  "parameters": {
    "flow_message_version": "3",
    "flow_action": "navigate",
    "flow_token": "<FLOW_TOKEN>",
    "flow_id": "{{Flow-ID}}",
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

