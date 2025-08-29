
# Action 13

## Structure

`Action13`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Parameters` | [`Parameters7`](../../doc/models/parameters-7.md) | Required | - | Parameters7 getParameters() | setParameters(Parameters7 parameters) |

## Example (as JSON)

```json
{
  "name": "review_order",
  "parameters": {
    "reference_id": "unique-reference-id-from-order-details-msg",
    "order": {
      "status": "processing",
      "description": "optional-text"
    }
  }
}
```

