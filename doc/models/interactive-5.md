
# Interactive 5

## Structure

`Interactive5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Action` | [`Action5`](../../doc/models/action-5.md) | Required | - | Action5 getAction() | setAction(Action5 action) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |

## Example (as JSON)

```json
{
  "type": "catalog_message",
  "body": {
    "text": "Hello! Thanks for your interest. Ordering is easy. Just visit our catalog and add items to purchase."
  },
  "action": {
    "name": "catalog_message",
    "parameters": {
      "thumbnail_product_retailer_id": "2lc20305pt"
    }
  },
  "footer": {
    "text": "Best grocery deals on WhatsApp!"
  }
}
```

