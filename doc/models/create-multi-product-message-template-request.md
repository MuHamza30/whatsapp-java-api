
# Create Multi Product Message Template Request

## Structure

`CreateMultiProductMessageTemplateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component10>`](../../doc/models/component-10.md) | Required | - | List<Component10> getComponents() | setComponents(List<Component10> components) |

## Example (as JSON)

```json
{
  "name": "abandoned_cart",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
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
        }
      ]
    },
    {
      "type": "BODY",
      "text": "Looks like you left some items in your cart! Use code {{1}} and you can get 10% off of all of them!",
      "example": {
        "body_text": [
          [
            "10OFF"
          ]
        ],
        "header_text": [
          "header_text8",
          "header_text9"
        ]
      },
      "format": "format2",
      "buttons": [
        {
          "type": "type2",
          "text": "text2"
        },
        {
          "type": "type2",
          "text": "text2"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "MPM",
          "text": "View items"
        }
      ],
      "format": "format2",
      "text": "text4",
      "example": {
        "header_text": [
          "header_text8",
          "header_text9"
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
      }
    }
  ]
}
```

