
# Button 13

## Structure

`Button13`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `FlowName` | `String` | Required | - | String getFlowName() | setFlowName(String flowName) |
| `NavigateScreen` | `String` | Required | - | String getNavigateScreen() | setNavigateScreen(String navigateScreen) |
| `FlowAction` | `String` | Required | - | String getFlowAction() | setFlowAction(String flowAction) |

## Example (as JSON)

```json
{
  "type": "FLOW",
  "text": "Check out this offer!",
  "flow_name": "{{Flow-Name}}",
  "navigate_screen": "<SCREEN_ID>",
  "flow_action": "navigate"
}
```

