
# Component 9

## Structure

`Component9`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Example` | [`Example`](../../doc/models/example.md) | Optional | - | Example getExample() | setExample(Example example) |
| `Buttons` | [`List<Button1>`](../../doc/models/button-1.md) | Optional | - | List<Button1> getButtons() | setButtons(List<Button1> buttons) |

## Example (as JSON)

```json
{
  "type": "BODY",
  "text": "Now shop for your favourite products right here on WhatsApp! Get Rs {{1}} off on all orders above {{2}}Rs! Valid for your first {{3}} orders placed on WhatsApp!",
  "example": {
    "body_text": [
      [
        "100",
        "400",
        "3"
      ]
    ]
  },
  "buttons": [
    {
      "type": "type2",
      "text": "text2"
    },
    {
      "type": "type2",
      "text": "text2"
    },
    {
      "type": "type2",
      "text": "text2"
    }
  ]
}
```

