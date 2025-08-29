
# Button 15

## Structure

`Button15`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `FlowId` | `String` | Required | - | String getFlowId() | setFlowId(String flowId) |
| `NavigateScreen` | `String` | Required | - | String getNavigateScreen() | setNavigateScreen(String navigateScreen) |
| `FlowAction` | `String` | Required | - | String getFlowAction() | setFlowAction(String flowAction) |

## Example (as JSON)

```json
{
  "type": "FLOW",
  "text": "Check out this offer!",
  "flow_id": "{{Flow-ID}}",
  "navigate_screen": "<SCREEN_ID>",
  "flow_action": "navigate"
}
```

