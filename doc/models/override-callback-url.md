
# Override Callback URL

## Structure

`OverrideCallbackURL`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<Datum5>`](../../doc/models/datum-5.md) | Required | - | List<Datum5> getData() | setData(List<Datum5> data) |

## Example (as JSON)

```json
{
  "data": [
    {
      "override_callback_uri": "https://alternate-endpoint-callback.com/webhook",
      "whatsapp_business_api_data": {
        "id": "670843887433847",
        "link": "https://www.facebook.com/games/?app_id=67084...",
        "name": "Jaspers Market"
      }
    }
  ]
}
```

