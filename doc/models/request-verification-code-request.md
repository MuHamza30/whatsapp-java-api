
# Request Verification Code Request

## Structure

`RequestVerificationCodeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CodeMethod` | `String` | Required | - | String getCodeMethod() | setCodeMethod(String codeMethod) |
| `Locale` | `String` | Required | - | String getLocale() | setLocale(String locale) |

## Example (as JSON)

```json
{
  "code_method": "SMS",
  "locale": "en_US"
}
```

