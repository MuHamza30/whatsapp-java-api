
# Example Response 5

## Structure

`ExampleResponse5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum6>`](../../doc/models/datum-6.md) | Required | - | List<Datum6> getData() | setData(List<Datum6> data) |
| `Paging` | [`Paging`](../../doc/models/paging.md) | Required | - | Paging getPaging() | setPaging(Paging paging) |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "2023_april_promo",
      "components": [
        {
          "type": "HEADER",
          "format": "TEXT",
          "text": "Fall Sale",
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
          "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
          "example": {
            "body_text": [
              [
                "Mark",
                "FALL25"
              ]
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
          "text": "Not interested in any of our sales? Tap Stop Promotions",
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
          "type": "BUTTONS",
          "buttons": [
            {
              "type": "QUICK_REPLY",
              "text": "Stop promotions"
            }
          ],
          "format": "format2",
          "text": "text4",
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
          }
        }
      ],
      "language": "en_US",
      "status": "REJECTED",
      "category": "MARKETING",
      "id": "920070352646140"
    }
  ],
  "paging": {
    "cursors": {
      "before": "MAZDZD",
      "after": "MjQZD"
    }
  }
}
```

