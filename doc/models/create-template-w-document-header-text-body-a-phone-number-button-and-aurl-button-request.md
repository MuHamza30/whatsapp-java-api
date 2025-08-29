
# Create Template W Document Header Text Body a Phone Number Button and AURL Button Request

## Structure

`CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component14>`](../../doc/models/component-14.md) | Required | - | List<Component14> getComponents() | setComponents(List<Component14> components) |

## Example (as JSON)

```json
{
  "name": "order_confirmation",
  "language": "en_US",
  "category": "UTILITY",
  "components": [
    {
      "type": "HEADER",
      "format": "DOCUMENT",
      "example": {
        "header_handle": [
          "4::YXBwbGljYXRpb24vcGRm:ARZVv4zuogJMxmAdS3_6T4o_K4ll2806avA7rWpikisTzYPsXXUeKk0REjS-hIM1rYrizHD7rQXj951TKgUFblgd_BDWVROCwRkg9Vhjj-cHNQ:e:1681237341:634974688087057:100089620928913:ARa1ZDhwbLZM3EENeeg"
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
          "url": "url6"
        },
        {
          "type": "type2",
          "text": "text2",
          "phone_number": "phone_number0",
          "url": "url6"
        }
      ]
    },
    {
      "type": "BODY",
      "text": "Thank you for your order, {{1}}! Your order number is {{2}}. Tap the PDF linked above to view your receipt. If you have any questions, please use the buttons below to contact support. Thanks again!",
      "example": {
        "body_text": [
          [
            "Mark",
            "860198-230332"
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
          "url": "url6"
        },
        {
          "type": "type2",
          "text": "text2",
          "phone_number": "phone_number0",
          "url": "url6"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "PHONE_NUMBER",
          "text": "Call",
          "phone_number": "16467043595"
        },
        {
          "type": "URL",
          "text": "Contact Support",
          "url": "https://www.examplesite.com/support"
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

