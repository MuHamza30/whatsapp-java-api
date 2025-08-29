
# Interactive 4

## Structure

`Interactive4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Header` | [`Header`](../../doc/models/header.md) | Required | - | Header getHeader() | setHeader(Header header) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action4`](../../doc/models/action-4.md) | Required | - | Action4 getAction() | setAction(Action4 action) |

## Example (as JSON)

```json
{
  "type": "product_list",
  "header": {
    "type": "<HEADER_TYPE>",
    "text": "<YOUR_TEXT_HEADER_CONTENT>"
  },
  "body": {
    "text": "<YOUR_TEXT_BODY_CONTENT>"
  },
  "footer": {
    "text": "<YOUR_TEXT_FOOTER_CONTENT>"
  },
  "action": {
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
}
```

