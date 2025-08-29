
# Component 7

## Structure

`Component7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `AddSecurityRecommendation` | `Boolean` | Optional | - | Boolean getAddSecurityRecommendation() | setAddSecurityRecommendation(Boolean addSecurityRecommendation) |
| `CodeExpirationMinutes` | `Integer` | Optional | - | Integer getCodeExpirationMinutes() | setCodeExpirationMinutes(Integer codeExpirationMinutes) |
| `Buttons` | [`List<Button4>`](../../doc/models/button-4.md) | Optional | - | List<Button4> getButtons() | setButtons(List<Button4> buttons) |

## Example (as JSON)

```json
{
  "type": "BODY",
  "add_security_recommendation": true,
  "code_expiration_minutes": 184,
  "buttons": [
    {
      "type": "type2",
      "otp_type": "otp_type4",
      "text": "text2"
    }
  ]
}
```

