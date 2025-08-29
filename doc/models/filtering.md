
# Filtering

## Structure

`Filtering`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Field` | `String` | Required | - | String getField() | setField(String field) |
| `Operator` | `String` | Required | - | String getOperator() | setOperator(String operator) |
| `Value` | `String` | Required | - | String getValue() | setValue(String value) |

## Example (as JSON)

```json
{
  "field": "account_mode",
  "operator": "EQUAL",
  "value": "SANDBOX"
}
```

