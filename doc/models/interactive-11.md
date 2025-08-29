
# Interactive 11

## Structure

`Interactive11`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Body` | [`Body`](../../doc/models/body.md) | Required | - | Body getBody() | setBody(Body body) |
| `Action` | [`Action13`](../../doc/models/action-13.md) | Required | - | Action13 getAction() | setAction(Action13 action) |

## Example (as JSON)

```json
{
  "type": "order_status",
  "body": {
    "text": "your-text-body-content"
  },
  "action": {
    "name": "review_order",
    "parameters": {
      "reference_id": "unique-reference-id-from-order-details-msg",
      "order": {
        "status": "processing",
        "description": "optional-text"
      }
    }
  }
}
```

