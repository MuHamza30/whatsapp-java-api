
# Datum 2

## Structure

`Datum2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `long` | Required | - | long getId() | setId(long id) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Currency` | `String` | Required | - | String getCurrency() | setCurrency(String currency) |
| `TimezoneId` | `String` | Required | - | String getTimezoneId() | setTimezoneId(String timezoneId) |
| `MessageTemplateNamespace` | `String` | Required | - | String getMessageTemplateNamespace() | setMessageTemplateNamespace(String messageTemplateNamespace) |

## Example (as JSON)

```json
{
  "id": 1906385232743451,
  "name": "My WhatsApp Business Account",
  "currency": "USD",
  "timezone_id": "1",
  "message_template_namespace": "abcdefghijk_12lmnop"
}
```

