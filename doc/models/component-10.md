
# Component 10

## Structure

`Component10`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Format` | `String` | Optional | - | String getFormat() | setFormat(String format) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Example` | [`Example4`](../../doc/models/example-4.md) | Optional | - | Example4 getExample() | setExample(Example4 example) |
| `Buttons` | [`List<Button1>`](../../doc/models/button-1.md) | Optional | - | List<Button1> getButtons() | setButtons(List<Button1> buttons) |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "TEXT",
  "text": "Forget something {{1}}?",
  "example": {
    "header_text": [
      "Pablo"
    ],
    "body_text": [
      [
        "body_text4",
        "body_text3",
        "body_text2"
      ],
      [
        "body_text4",
        "body_text3",
        "body_text2"
      ],
      [
        "body_text4",
        "body_text3",
        "body_text2"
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

