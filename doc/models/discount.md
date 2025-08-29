
# Discount

## Structure

`Discount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Value` | `int` | Required | - | int getValue() | setValue(int value) |
| `Offset` | `int` | Required | - | int getOffset() | setOffset(int offset) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `DiscountProgramName` | `String` | Required | - | String getDiscountProgramName() | setDiscountProgramName(String discountProgramName) |

## Example (as JSON)

```json
{
  "value": 1000,
  "offset": 100,
  "description": "optional_text",
  "discount_program_name": "optional_text"
}
```

