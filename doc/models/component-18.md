
# Component 18

## Structure

`Component18`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Buttons` | [`List<Button15>`](../../doc/models/button-15.md) | Optional | - | List<Button15> getButtons() | setButtons(List<Button15> buttons) |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_id": "flow_id2",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_id": "flow_id2",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

