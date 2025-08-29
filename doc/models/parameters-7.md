
# Parameters 7

## Structure

`Parameters7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ReferenceId` | `String` | Required | - | String getReferenceId() | setReferenceId(String referenceId) |
| `Order` | [`Order1`](../../doc/models/order-1.md) | Required | - | Order1 getOrder() | setOrder(Order1 order) |

## Example (as JSON)

```json
{
  "reference_id": "unique-reference-id-from-order-details-msg",
  "order": {
    "status": "processing",
    "description": "optional-text"
  }
}
```

