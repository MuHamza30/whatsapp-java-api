
# Create Authentication Template WOTP Copy Code Button Request

## Structure

`CreateAuthenticationTemplateWOTPCopyCodeButtonRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `Category` | `String` | Required | - | String getCategory() | setCategory(String category) |
| `Components` | [`List<Component7>`](../../doc/models/component-7.md) | Required | - | List<Component7> getComponents() | setComponents(List<Component7> components) |

## Example (as JSON)

```json
{
  "name": "authentication_code_copy_code_button",
  "language": "en_US",
  "category": "AUTHENTICATION",
  "components": [
    {
      "type": "BODY",
      "add_security_recommendation": true,
      "code_expiration_minutes": 242,
      "buttons": [
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2"
        },
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2"
        }
      ]
    },
    {
      "type": "FOOTER",
      "code_expiration_minutes": 10,
      "add_security_recommendation": false,
      "buttons": [
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2"
        },
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "OTP",
          "otp_type": "COPY_CODE",
          "text": "Copy Code"
        }
      ],
      "add_security_recommendation": false,
      "code_expiration_minutes": 242
    }
  ]
}
```

