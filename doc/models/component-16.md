
# Component 16

## Structure

`Component16`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Buttons` | [`List<Button13>`](../../doc/models/button-13.md) | Optional | - | List<Button13> getButtons() | setButtons(List<Button13> buttons) |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_name": "flow_name6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

