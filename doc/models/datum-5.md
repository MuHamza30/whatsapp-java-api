
# Datum 5

## Structure

`Datum5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OverrideCallbackUri` | `String` | Required | - | String getOverrideCallbackUri() | setOverrideCallbackUri(String overrideCallbackUri) |
| `WhatsappBusinessApiData` | [`WhatsappBusinessApiData`](../../doc/models/whatsapp-business-api-data.md) | Required | - | WhatsappBusinessApiData getWhatsappBusinessApiData() | setWhatsappBusinessApiData(WhatsappBusinessApiData whatsappBusinessApiData) |

## Example (as JSON)

```json
{
  "override_callback_uri": "https://alternate-endpoint-callback.com/webhook",
  "whatsapp_business_api_data": {
    "id": "670843887433847",
    "link": "https://www.facebook.com/games/?app_id=67084...",
    "name": "Jaspers Market"
  }
}
```

