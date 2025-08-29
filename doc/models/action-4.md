
# Action 4

## Structure

`Action4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CatalogId` | `String` | Required | - | String getCatalogId() | setCatalogId(String catalogId) |
| `Sections` | [`List<Section2>`](../../doc/models/section-2.md) | Required | - | List<Section2> getSections() | setSections(List<Section2> sections) |

## Example (as JSON)

```json
{
  "catalog_id": "146265584024623",
  "sections": [
    {
      "title": "<SECTION1_TITLE>",
      "product_items": [
        {
          "product_retailer_id": "<YOUR_PRODUCT1_SKU_IN_CATALOG>"
        },
        {
          "product_retailer_id": "<YOUR_SECOND_PRODUCT1_SKU_IN_CATALOG>"
        }
      ]
    },
    {
      "title": "<SECTION2_TITLE>",
      "product_items": [
        {
          "product_retailer_id": "<YOUR_PRODUCT2_SKU_IN_CATALOG>"
        },
        {
          "product_retailer_id": "<YOUR_SECOND_PRODUCT2_SKU_IN_CATALOG>"
        }
      ]
    }
  ]
}
```

