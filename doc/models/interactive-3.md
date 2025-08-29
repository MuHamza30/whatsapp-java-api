
# Interactive 3

## Structure

`Interactive3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Footer` | [`Footer`](../../doc/models/footer.md) | Required | - | Footer getFooter() | setFooter(Footer footer) |
| `Action` | [`Action3`](../../doc/models/action-3.md) | Required | - | Action3 getAction() | setAction(Action3 action) |

## Example (as JSON)

```json
{
  "type": "product",
  "body": {
    "text": "<OPTIONAL_BODY_TEXT>"
  },
  "footer": {
    "text": "<OPTIONAL_FOOTER_TEXT>"
  },
  "action": {
    "catalog_id": "367025965434465",
    "product_retailer_id": "<ID_TEST_ITEM_1>"
  }
}
```

