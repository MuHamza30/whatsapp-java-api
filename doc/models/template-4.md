
# Template 4

## Structure

`Template4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | [`Language`](../../doc/models/language.md) | Required | - | Language getLanguage() | setLanguage(Language language) |
| `Components` | [`List<Component3>`](../../doc/models/component-3.md) | Required | - | List<Component3> getComponents() | setComponents(List<Component3> components) |

## Example (as JSON)

```json
{
  "name": "intro_catalog_offer",
  "language": {
    "code": "en_US"
  },
  "components": [
    {
      "type": "body",
      "parameters": [
        {
          "type": "text",
          "text": "100",
          "action": {
            "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
          }
        },
        {
          "type": "text",
          "text": "400",
          "action": {
            "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
          }
        },
        {
          "type": "text",
          "text": "3",
          "action": {
            "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
          }
        }
      ],
      "sub_type": "sub_type8",
      "index": 158
    },
    {
      "type": "button",
      "sub_type": "CATALOG",
      "index": 0,
      "parameters": [
        {
          "type": "action",
          "action": {
            "thumbnail_product_retailer_id": "2lc20305pt"
          },
          "text": "text4"
        }
      ]
    }
  ]
}
```

