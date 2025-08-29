
# Component 12

## Structure

`Component12`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Format` | `String` | Optional | - | String getFormat() | setFormat(String format) |
| `Example` | [`Example6`](../../doc/models/example-6.md) | Optional | - | Example6 getExample() | setExample(Example6 example) |
| `Text` | `String` | Optional | - | String getText() | setText(String text) |
| `Buttons` | [`List<Button9>`](../../doc/models/button-9.md) | Optional | - | List<Button9> getButtons() | setButtons(List<Button9> buttons) |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "IMAGE",
  "example": {
    "header_handle": [
      "4::aW..."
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
  "text": "text2",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6",
      "example": [
        "example8",
        "example9"
      ]
    },
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6",
      "example": [
        "example8",
        "example9"
      ]
    }
  ]
}
```

