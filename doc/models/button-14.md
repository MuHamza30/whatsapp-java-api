
# Button 14

## Structure

`Button14`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `FlowJson` | `String` | Required | - | String getFlowJson() | setFlowJson(String flowJson) |
| `NavigateScreen` | `String` | Required | - | String getNavigateScreen() | setNavigateScreen(String navigateScreen) |
| `FlowAction` | `String` | Required | - | String getFlowAction() | setFlowAction(String flowAction) |

## Example (as JSON)

```json
{
  "type": "FLOW",
  "text": "Check out this offer!",
  "flow_json": "{\"version\":\"5.0\",\"screens\":[{\"id\":\"WELCOME_SCREEN\",\"layout\":{\"type\":\"SingleColumnLayout\",\"children\":[{\"type\":\"TextHeading\",\"text\":\"Hello World\"},{\"type\":\"Footer\",\"label\":\"Complete\",\"on-click-action\":{\"name\":\"complete\",\"payload\":{}}}]},\"title\":\"Welcome\",\"terminal\":true,\"success\":true,\"data\":{}}]}",
  "navigate_screen": "WELCOME_SCREEN",
  "flow_action": "navigate"
}
```

