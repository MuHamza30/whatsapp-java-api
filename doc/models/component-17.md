
# Component 17

## Structure

`Component17`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Buttons` | [`List<Button14>`](../../doc/models/button-14.md) | Optional | - | List<Button14> getButtons() | setButtons(List<Button14> buttons) |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

