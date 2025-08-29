
# Parameters 4

## Structure

`Parameters4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FlowMessageVersion` | `String` | Required | - | String getFlowMessageVersion() | setFlowMessageVersion(String flowMessageVersion) |
| `FlowAction` | `String` | Required | - | String getFlowAction() | setFlowAction(String flowAction) |
| `FlowToken` | `String` | Required | - | String getFlowToken() | setFlowToken(String flowToken) |
| `FlowName` | `String` | Required | - | String getFlowName() | setFlowName(String flowName) |
| `FlowCta` | `String` | Required | - | String getFlowCta() | setFlowCta(String flowCta) |
| `FlowActionPayload` | [`FlowActionPayload`](../../doc/models/flow-action-payload.md) | Required | - | FlowActionPayload getFlowActionPayload() | setFlowActionPayload(FlowActionPayload flowActionPayload) |

## Example (as JSON)

```json
{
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
```

