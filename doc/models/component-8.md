
# Component 8

## Structure

`Component8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `AddSecurityRecommendation` | `Boolean` | Optional | - | Boolean getAddSecurityRecommendation() | setAddSecurityRecommendation(Boolean addSecurityRecommendation) |
| `CodeExpirationMinutes` | `Integer` | Optional | - | Integer getCodeExpirationMinutes() | setCodeExpirationMinutes(Integer codeExpirationMinutes) |
| `Buttons` | [`List<Button5>`](../../doc/models/button-5.md) | Optional | - | List<Button5> getButtons() | setButtons(List<Button5> buttons) |

## Example (as JSON)

```json
{
  "type": "BODY",
  "add_security_recommendation": true,
  "code_expiration_minutes": 238,
  "buttons": [
    {
      "type": "type2",
      "otp_type": "otp_type4",
      "text": "text2",
      "autofill_text": "autofill_text0",
      "package_name": "package_name2",
      "signature_hash": "signature_hash6"
    }
  ]
}
```

