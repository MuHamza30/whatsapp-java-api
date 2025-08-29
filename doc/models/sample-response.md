
# Sample Response

## Structure

`SampleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Data19>`](../../doc/models/data-19.md) | Required | - | List<Data19> getData() | setData(List<Data19> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "entity_name": "Lucky Shrub",
      "entity_type": "Partnership",
      "is_registered": true,
      "grievance_officer_details": {
        "name": "Chandravati P.",
        "email": "chandravati@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "customer_care_details": {
        "email": "support@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "messaging_product": "whatsapp"
    }
  ]
}
```

