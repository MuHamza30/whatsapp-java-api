
# Create Template W Image Header Text Body Text Footer and 2 Call to Action Buttons Request

## Structure

`CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component12>`](../../doc/models/component-12.md) | Required | - | List<Component12> getComponents() | setComponents(List<Component12> components) |

## Example (as JSON)

```json
{
  "name": "limited_time_offer_tuscan_getaway_2023",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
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
      "text": "text4",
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
    },
    {
      "type": "BODY",
      "text": "Hi {{1}}! For a limited time only you can get our {{2}} for as low as {{3}}. Tap the Offer Details button for more information.",
      "example": {
        "body_text": [
          [
            "Mark",
            "Tuscan Getaway package",
            "800"
          ]
        ],
        "header_handle": [
          "header_handle2",
          "header_handle3"
        ]
      },
      "format": "format2",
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
    },
    {
      "type": "FOOTER",
      "text": "Offer valid until May 31, 2023",
      "format": "format2",
      "example": {
        "header_handle": [
          "header_handle2",
          "header_handle3"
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
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "PHONE_NUMBER",
          "text": "Call",
          "phone_number": "15550051310"
        },
        {
          "type": "URL",
          "text": "Shop Now",
          "url": "https://www.examplesite.com/shop?promo={{1}}",
          "example": [
            "summer2023"
          ]
        }
      ],
      "format": "format2",
      "example": {
        "header_handle": [
          "header_handle2",
          "header_handle3"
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
      "text": "text4"
    }
  ]
}
```

