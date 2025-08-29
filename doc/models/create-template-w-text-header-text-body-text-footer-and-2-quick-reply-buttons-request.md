
# Create Template W Text Header Text Body Text Footer and 2 Quick Reply Buttons Request

## Structure

`CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest`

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
  "name": "seasonal_promotion_text_only",
  "language": "en",
  "category": "MARKETING",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Our {{1}} is on!",
      "example": {
        "header_text": [
          "Summer Sale"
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
      "text": "Shop now through {{1}} and use code {{2}} to get {{3}} off of all merchandise.",
      "example": {
        "body_text": [
          [
            "the end of August",
            "25OFF",
            "25%"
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
      "type": "FOOTER",
      "text": "Use the buttons below to manage your marketing subscriptions",
      "format": "format2",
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
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "Unsubcribe from Promos"
        },
        {
          "type": "QUICK_REPLY",
          "text": "Unsubscribe from All"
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

