
# Component 3

## Structure

`Component3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Parameters` | [`List<Parameters1>`](../../doc/models/parameters-1.md) | Required | - | List<Parameters1> getParameters() | setParameters(List<Parameters1> parameters) |
| `SubType` | `String` | Optional | - | String getSubType() | setSubType(String subType) |
| `Index` | `Integer` | Optional | - | Integer getIndex() | setIndex(Integer index) |

## Example (as JSON)

```json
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
  "index": 84
}
```

