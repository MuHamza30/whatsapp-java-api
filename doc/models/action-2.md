
# Action 2

## Structure

`Action2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Buttons` | [`List<Button>`](../../doc/models/button.md) | Required | - | List<Button> getButtons() | setButtons(List<Button> buttons) |

## Example (as JSON)

```json
{
  "buttons": [
    {
      "type": "reply",
      "reply": {
        "id": "<UNIQUE_BUTTON_ID_1>",
        "title": "<BUTTON_TITLE_1>"
      }
    },
    {
      "type": "reply",
      "reply": {
        "id": "<UNIQUE_BUTTON_ID_2>",
        "title": "<BUTTON_TITLE_2>"
      }
    }
  ]
}
```

