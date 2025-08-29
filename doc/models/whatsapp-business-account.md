
# Whatsapp Business Account

## Structure

`WhatsappBusinessAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `TimezoneId` | `String` | Required | - | String getTimezoneId() | setTimezoneId(String timezoneId) |
| `BusinessType` | `String` | Required | - | String getBusinessType() | setBusinessType(String businessType) |
| `MessageTemplateNamespace` | `String` | Required | - | String getMessageTemplateNamespace() | setMessageTemplateNamespace(String messageTemplateNamespace) |

## Example (as JSON)

```json
{
  "id": "waba-1",
  "name": "My Awesome WABA",
  "timezone_id": "54",
  "business_type": "ent",
  "message_template_namespace": "namespace-1"
}
```

