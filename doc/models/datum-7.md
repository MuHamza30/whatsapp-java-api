
# Datum 7

## Structure

`Datum7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `PreviousCategory` | `String` | Optional | - | String getPreviousCategory() | setPreviousCategory(String previousCategory) |
| `Components` | [`List<Component6>`](../../doc/models/component-6.md) | Required | - | List<Component6> getComponents() | setComponents(List<Component6> components) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |

## Example (as JSON)

```json
{
  "name": "hello_world",
  "previous_category": "ACCOUNT_UPDATE",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Hello World",
      "example": {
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
      "text": "Welcome and congratulations!! This message demonstrates your ability to send a message notification from WhatsApp Business Platform’s Cloud API. Thank you for taking the time to test with us.",
      "format": "format2",
      "example": {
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
      "type": "FOOTER",
      "text": "WhatsApp Business API Team",
      "format": "format2",
      "example": {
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
    }
  ],
  "language": "en_US",
  "status": "APPROVED",
  "category": "MARKETING",
  "id": "1192339204654487"
}
```

