
# Get All Subscriptions for AWABA

## Structure

`GetAllSubscriptionsForAWABA`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum4>`](../../doc/models/datum-4.md) | Required | - | List<Datum4> getData() | setData(List<Datum4> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "whatsapp_business_api_data": {
        "link": "<APP1_LINK>",
        "name": "<APP1_NAME>",
        "id": "7234002551525653"
      }
    },
    {
      "whatsapp_business_api_data": {
        "link": "<APP2_LINK>",
        "name": "<APP2_LINK>",
        "id": "3736565603394103"
      }
    }
  ]
}
```

