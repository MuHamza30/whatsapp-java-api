
# Get List of Shared WAB As

## Structure

`GetListOfSharedWABAs`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum2>`](../../doc/models/datum-2.md) | Required | - | List<Datum2> getData() | setData(List<Datum2> data) |
| `Paging` | [`Paging`](../../doc/models/paging.md) | Required | - | Paging getPaging() | setPaging(Paging paging) |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": 1906385232743451,
      "name": "My WhatsApp Business Account",
      "currency": "USD",
      "timezone_id": "1",
      "message_template_namespace": "abcdefghijk_12lmnop"
    },
    {
      "id": 1972385232742141,
      "name": "My Regional Account",
      "currency": "INR",
      "timezone_id": "5",
      "message_template_namespace": "12abcdefghijk_34lmnop"
    }
  ],
  "paging": {
    "cursors": {
      "before": "abcdefghij",
      "after": "klmnopqr"
    }
  }
}
```

